# Django Todo -- AWS EKS Deployment

A hands-on DevOps project that deploys a Django Todo application to
**Amazon EKS** and demonstrates persistent storage with **Amazon EBS**,
plus secure access to **AWS Secrets Manager** using IAM Roles for
Service Accounts (IRSA).

> **Security:** Never commit AWS credentials, secret values, `.env`
> files, private keys, kubeconfig files, or Terraform state to GitHub.
> The examples below use placeholders where account-specific values are
> required.

## Architecture

``` text
                         Users
                           |
                    AWS Load Balancer
                           |
                    Kubernetes Service
                           |
                 Django Todo Deployment
                    (EKS worker nodes)
                           |
             +-------------+-------------+
             |                           |
       Persistent Volume             Service Account
          Claim (PVC)                 django-todo-sa
             |                           |
        EBS CSI Driver              IRSA / OIDC
             |                           |
        Amazon EBS                 IAM Role
                                         |
                                  Secrets Manager
```

### AWS and Kubernetes components

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  Amazon EKS                          Runs the Kubernetes cluster

  EKS managed node group              Provides worker nodes

  Amazon ECR                          Stores the Django container image

  Kubernetes Deployment               Runs the Django Todo application

  Kubernetes Service                  Exposes the application

  EBS CSI driver                      Provisions EBS volumes for
                                      Kubernetes

  PersistentVolumeClaim (PVC)         Requests persistent storage for
                                      Django data

  Amazon EBS (`gp3`)                  Stores persistent application data

  AWS Secrets Manager                 Stores application secrets

  IAM OIDC provider + IRSA            Allows a Kubernetes ServiceAccount
                                      to assume an IAM role

  IAM policy and role                 Grant narrowly scoped access to a
                                      specific secret
  -----------------------------------------------------------------------

## Project configuration

The lab was deployed with the following example configuration. Update
these values when recreating the project in another AWS account or
region.

  Setting                               Value
  ------------------------------------- ---------------------------
  AWS region                            `ap-southeast-2`
  EKS cluster                           `my-new-cluster`
  Kubernetes namespace                  `django-todo`
  ECR repository                        `django-todo`
  Container image tag used in the lab   `v2`
  Deployment                            `django-todo`
  ServiceAccount                        `django-todo-sa`
  IAM role                              `DjangoTodoSecretsRole`
  IAM policy                            `DjangoTodoSecretsPolicy`
  Secrets Manager secret name           `django-todo/database`
  StorageClass                          `gp3`
  PVC                                   `django-todo-pvc`
  PVC size                              `2Gi`
  Persistent mount path                 `/var/lib/django`

## Prerequisites

Install and configure:

-   AWS CLI
-   `kubectl`
-   `eksctl`
-   Docker
-   An AWS identity with the required permissions to create and manage
    the resources in this lab

Check the tools:

``` cmd
aws --version
kubectl version --client
eksctl version
docker --version
```

Check the active AWS identity and region:

``` cmd
aws sts get-caller-identity
aws configure get region
```

Set the region for the current Windows CMD session:

``` cmd
set AWS_DEFAULT_REGION=ap-southeast-2
```

## 1. Create or connect to the EKS cluster

For an existing cluster, update kubeconfig:

``` cmd
aws eks update-kubeconfig --name my-new-cluster --region ap-southeast-2
```

Verify the Kubernetes connection:

``` cmd
kubectl get nodes
kubectl get namespaces
```

Create the application namespace if it does not already exist:

``` cmd
kubectl create namespace django-todo
```

If it already exists, Kubernetes will report `AlreadyExists`; continue
using the existing namespace.

## 2. Build and push the Docker image to ECR

Set your account ID and repository details. Replace the example account
ID if using another account.

``` cmd
set AWS_ACCOUNT_ID=YOUR_AWS_ACCOUNT_ID
set AWS_REGION=ap-southeast-2
set ECR_REPOSITORY=django-todo
set IMAGE_TAG=v2
```

Create the ECR repository if needed:

``` cmd
aws ecr create-repository --repository-name %ECR_REPOSITORY% --region %AWS_REGION%
```

Authenticate Docker to ECR:

``` cmd
aws ecr get-login-password --region %AWS_REGION% | docker login --username AWS --password-stdin %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com
```

Build, tag, and push the image from the directory containing the
Dockerfile:

``` cmd
docker build -t %ECR_REPOSITORY%:%IMAGE_TAG% .
docker tag %ECR_REPOSITORY%:%IMAGE_TAG% %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/%ECR_REPOSITORY%:%IMAGE_TAG%
docker push %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/%ECR_REPOSITORY%:%IMAGE_TAG%
```

## 3. Configure persistent storage with EBS

The EBS CSI driver must be installed and have the required IAM
permissions. In this lab, the EBS CSI driver was installed as an EKS
add-on and its IAM role was configured.

Check the add-on:

``` cmd
aws eks describe-addon --cluster-name my-new-cluster --addon-name aws-ebs-csi-driver --region ap-southeast-2
```

Create a `gp3` StorageClass (for example, save as `storageclass.yaml`):

``` yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain
parameters:
  type: gp3
  fsType: ext4
```

Apply it:

``` cmd
kubectl apply -f storageclass.yaml
```

Create a `PersistentVolumeClaim` (save as `django-todo-pvc.yaml`):

``` yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: django-todo-pvc
  namespace: django-todo
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 2Gi
```

Apply and verify:

``` cmd
kubectl apply -f django-todo-pvc.yaml
kubectl get pvc -n django-todo
kubectl get pv
```

The PVC is mounted in the Django container at `/var/lib/django`. The
Django database file used in this lab is SQLite (`db.sqlite3`), so the
database file is stored on the mounted persistent volume when the
application is configured to use that path.

**Important:** A PVC is not a backup. Keep backups of important data.
With a `Retain` reclaim policy, deleting the PVC does not automatically
mean the underlying EBS volume should be discarded. Review and clean up
retained volumes deliberately.

## 4. Store application secrets in AWS Secrets Manager

Create a secret in the AWS Secrets Manager console, or use the CLI.
Example secret name:

``` text
django-todo/database
```

Example JSON structure (use your own values; do not commit real values):

``` json
{
  "DB_USERNAME": "REPLACE_WITH_USERNAME",
  "DB_PASSWORD": "REPLACE_WITH_PASSWORD"
}
```

Copy the **complete secret ARN** after creating it. Secrets Manager ARNs
include a generated suffix. Use the exact ARN in the IAM permissions
policy.

For example, the IAM policy should allow only the required action on the
one secret:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "REPLACE_WITH_THE_FULL_SECRET_ARN"
    }
  ]
}
```

If the secret uses a customer-managed KMS key, the role may also require
narrowly scoped `kms:Decrypt` permission for that key.

> The current lab's Django configuration uses SQLite. The example
> database username/password secret is used to test IAM access from a
> pod; it does not automatically change Django's database configuration.

## 5. Configure IRSA (IAM Roles for Service Accounts)

IRSA allows a Kubernetes ServiceAccount to obtain temporary AWS
credentials for an IAM role. The application pod does not need
long-lived AWS access keys.

### 5.1 Get the cluster OIDC issuer

``` cmd
aws eks describe-cluster --name my-new-cluster --region ap-southeast-2 --query "cluster.identity.oidc.issuer" --output text
```

### 5.2 Associate the OIDC provider

Run this if the cluster's OIDC provider has not already been associated:

``` cmd
eksctl utils associate-iam-oidc-provider --cluster my-new-cluster --region ap-southeast-2 --approve
```

### 5.3 Create the IAM role trust relationship

Create an IAM role named `DjangoTodoSecretsRole` with a **Web identity**
trust relationship for the cluster's OIDC provider.

The trust policy must restrict both the audience and the exact
Kubernetes ServiceAccount subject. Replace the OIDC ID below with the ID
from your cluster's issuer URL.

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:oidc-provider/oidc.eks.ap-southeast-2.amazonaws.com/id/YOUR_OIDC_ID"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.ap-southeast-2.amazonaws.com/id/YOUR_OIDC_ID:aud": "sts.amazonaws.com",
          "oidc.eks.ap-southeast-2.amazonaws.com/id/YOUR_OIDC_ID:sub": "system:serviceaccount:django-todo:django-todo-sa"
        }
      }
    }
  ]
}
```

Attach the Secrets Manager permissions policy from section 4 to this
role. The role's **trust policy** controls who can assume the role; its
**permissions policy** controls what the role can do. These are
different policies.

### 5.4 Create the Kubernetes ServiceAccount

Save as `django-todo-sa.yaml`:

``` yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: django-todo-sa
  namespace: django-todo
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/DjangoTodoSecretsRole
```

Apply and verify:

``` cmd
kubectl apply -f django-todo-sa.yaml
kubectl describe serviceaccount django-todo-sa -n django-todo
```

## 6. Deploy the Django application

Save as `deployment.yaml`. Update the image URI to match the ECR
repository and tag you pushed.

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: django-todo
  namespace: django-todo
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: django-todo
  template:
    metadata:
      labels:
        app: django-todo
    spec:
      serviceAccountName: django-todo-sa
      containers:
        - name: django-todo
          image: YOUR_AWS_ACCOUNT_ID.dkr.ecr.ap-southeast-2.amazonaws.com/django-todo:v2
          imagePullPolicy: Always
          ports:
            - containerPort: 8000
          command: ["sh", "-c"]
          args:
            - python manage.py migrate && exec python manage.py runserver 0.0.0.0:8000
          volumeMounts:
            - name: django-storage
              mountPath: /var/lib/django
      volumes:
        - name: django-storage
          persistentVolumeClaim:
            claimName: django-todo-pvc
```

Apply and check the rollout:

``` cmd
kubectl apply -f deployment.yaml
kubectl rollout status deployment/django-todo -n django-todo
kubectl get pods -n django-todo -o wide
kubectl logs deployment/django-todo -n django-todo
```

The application must be configured to store its SQLite database at
`/var/lib/django/db.sqlite3` for the PVC mount to persist that database.
Confirm the database path in Django settings.

## 7. Expose the application with a Kubernetes Service

Save as `service.yaml`:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: django-todo-service
  namespace: django-todo
spec:
  type: LoadBalancer
  selector:
    app: django-todo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
```

Apply and wait for the external address:

``` cmd
kubectl apply -f service.yaml
kubectl get service django-todo-service -n django-todo --watch
```

When an external address is assigned, open it in a browser. A
`LoadBalancer` Service provisions AWS load-balancing infrastructure and
can incur charges.

## 8. Test IRSA and Secrets Manager access from a pod

First, verify that the Django pod has the IRSA environment variables:

``` cmd
kubectl exec deployment/django-todo -n django-todo -- printenv AWS_ROLE_ARN
kubectl exec deployment/django-todo -n django-todo -- printenv AWS_WEB_IDENTITY_TOKEN_FILE
```

Expected values should reference the IAM role and the projected web
identity token file.

To test AWS access without changing the Django application code, run a
temporary AWS CLI pod using the same ServiceAccount:

``` cmd
kubectl run secrets-identity -n django-todo --rm -it --restart=Never --image=public.ecr.aws/aws-cli/aws-cli:latest --overrides="{\"apiVersion\":\"v1\",\"spec\":{\"serviceAccountName\":\"django-todo-sa\"}}" -- sts get-caller-identity
```

The returned ARN should be an assumed-role ARN for
`DjangoTodoSecretsRole`.

Test that the pod can read the secret:

``` cmd
kubectl run secrets-read -n django-todo --rm -it --restart=Never --image=public.ecr.aws/aws-cli/aws-cli:latest --overrides="{\"apiVersion\":\"v1\",\"spec\":{\"serviceAccountName\":\"django-todo-sa\"}}" -- secretsmanager get-secret-value --secret-id django-todo/database --region ap-southeast-2 --query SecretString --output text
```

This command prints the secret value in the terminal. Avoid sharing the
output or saving it in screenshots or logs. For a safer access-only
test, omit `--query SecretString --output text` and query only metadata
such as the ARN.

## 9. Useful troubleshooting commands

``` cmd
kubectl get all -n django-todo
kubectl get pvc -n django-todo
kubectl get pv
kubectl describe pod -n django-todo POD_NAME
kubectl describe pvc django-todo-pvc -n django-todo
kubectl logs deployment/django-todo -n django-todo
kubectl get events -n django-todo --sort-by=.metadata.creationTimestamp
aws eks describe-addon --cluster-name my-new-cluster --addon-name aws-ebs-csi-driver --region ap-southeast-2
```

Common issues:

-   **`AccessDenied` from Secrets Manager:** Check the role's attached
    permissions policy, exact secret ARN, region, and any KMS key
    permissions.
-   **`AccessDenied` / web identity errors when assuming the role:**
    Check the OIDC provider, IAM trust policy, `aud`, `sub`, namespace,
    ServiceAccount name, and ServiceAccount annotation.
-   **PVC remains `Pending`:** Check the EBS CSI add-on, its IAM role,
    StorageClass, node availability, and pod events.
-   **Pod cannot pull image:** Check the ECR image URI/tag and
    worker-node ECR pull permissions.
-   **Service has no external address:** Check AWS Load Balancer
    provisioning events and the cluster's subnet/network configuration.

## 10. Cleanup and cost awareness

AWS resources used by this project can incur charges, including EKS
control plane, EC2 worker nodes, EBS volumes, load balancers, public
IPv4 addresses, and CloudWatch logs.

Before deleting anything, decide whether you need to preserve the
database volume.

Inspect resources:

``` cmd
kubectl get all -n django-todo
kubectl get pvc -n django-todo
kubectl get pv
```

Delete the Service and Deployment when no longer needed:

``` cmd
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```

Do not delete the PVC or EBS volume if you need the stored data. If you
intentionally want to remove storage, first confirm that you have a
backup and understand the PV reclaim policy.

Delete the cluster only when you are sure no workloads or data need to
remain:

``` cmd
eksctl delete cluster --name my-new-cluster --region ap-southeast-2
```

Afterward, check AWS for retained EBS volumes, snapshots, load
balancers, Elastic IPs, and other resources that may remain billable.
Delete only resources you have positively identified as belonging to
this lab and no longer need.

## Learning outcomes

By completing this project, you practise:

-   Building and publishing a container image to Amazon ECR
-   Deploying a Django application to Amazon EKS
-   Exposing an application with a Kubernetes LoadBalancer Service
-   Using Kubernetes Deployments, namespaces, ServiceAccounts, and
    Services
-   Provisioning persistent storage with EBS CSI, StorageClass, PV, and
    PVC
-   Storing sensitive configuration in AWS Secrets Manager
-   Configuring IAM OIDC federation and IRSA
-   Granting least-privilege access to AWS services from Kubernetes pods
-   Validating AWS identity and secret retrieval from a pod without
    embedding AWS access keys

## Repository hygiene

Recommended `.gitignore` entries:

``` gitignore
.env
.env.*
!.env.example
*.pem
*.key
.aws/
.kube/
terraform.tfstate
terraform.tfstate.*
.terraform/
__pycache__/
*.py[cod]
db.sqlite3
```

Review the ignore list against your project before committing. Do not
commit real credentials or secret values.