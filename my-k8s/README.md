# Django Todo on Amazon EKS

A step-by-step reference for deploying the Django Todo application to
Amazon EKS, storing application data on Amazon EBS through the EBS CSI
driver, and allowing Kubernetes pods to retrieve secrets from AWS
Secrets Manager using IAM Roles for Service Accounts (IRSA).

> **Lab environment used**
>
> -   AWS account: ``
> -   AWS Region: `ap-southeast-2` (Sydney)
> -   EKS cluster: `my-new-cluster`
> -   Kubernetes namespace: `django-todo`
> -   ECR repository/image: `django-todo`
> -   Kubernetes Deployment: `django-todo`
> -   PVC: `django-todo-pvc`
> -   StorageClass: `gp3`
>
> Change these values if you are creating the project in another
> account, region, cluster, or namespace.

------------------------------------------------------------------------

## 1. Architecture

The lab uses:

-   **Amazon ECR** to store the Django container image.
-   **Amazon EKS** to run the Kubernetes workloads.
-   **Amazon EBS** to persist the SQLite database file.
-   **EBS CSI driver** to provision and attach EBS volumes to Kubernetes
    pods.
-   **AWS Secrets Manager** to store sensitive configuration.
-   **IAM OIDC provider and IRSA** to give a Kubernetes ServiceAccount
    permission to read a specific secret without putting AWS access keys
    in the pod.

The data path for persistent storage is:

`Django pod -> PVC -> PV -> Amazon EBS volume`

The secret access path is:

`Django pod/test pod -> Kubernetes ServiceAccount -> IAM role through IRSA -> AWS STS -> Secrets Manager`

------------------------------------------------------------------------

## 2. Prerequisites

Install and configure these tools on the machine from which you
administer the cluster:

-   AWS CLI
-   `kubectl`
-   `eksctl`
-   Docker
-   Git

Check the tools:

``` cmd
aws --version
kubectl version --client
eksctl version
docker --version
git --version
```

Configure AWS CLI credentials. Use your own configured profile if you
have one:

``` cmd
aws configure
```

Check which AWS identity is active:

``` cmd
aws sts get-caller-identity
```

Set the region for commands that support the AWS CLI default region:

``` cmd
aws configure set region ap-southeast-2
```

Confirm that the cluster exists and that your kubeconfig points to it:

``` cmd
aws eks describe-cluster --name my-new-cluster --region ap-southeast-2
aws eks update-kubeconfig --name my-new-cluster --region ap-southeast-2
kubectl get nodes
```

All worker nodes should show `Ready` before continuing.

------------------------------------------------------------------------

## 3. Create the ECR repository and publish the image

Create the repository (skip this if it already exists):

``` cmd
aws ecr create-repository --repository-name django-todo --region ap-southeast-2
```

Set the account ID and image URI in Windows CMD:

``` cmd
set AWS_ACCOUNT_ID=010419734366
set AWS_REGION=ap-southeast-2
set ECR_REPO=django-todo
set IMAGE_TAG=v2
set IMAGE_URI=%AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com/%ECR_REPO%:%IMAGE_TAG%
```

Authenticate Docker to ECR:

``` cmd
aws ecr get-login-password --region %AWS_REGION% | docker login --username AWS --password-stdin %AWS_ACCOUNT_ID%.dkr.ecr.%AWS_REGION%.amazonaws.com
```

From the directory containing the Dockerfile, build, tag, and push the
image:

``` cmd
docker build -t django-todo:%IMAGE_TAG% .
docker tag django-todo:%IMAGE_TAG% %IMAGE_URI%
docker push %IMAGE_URI%
```

Check that the image is in ECR:

``` cmd
aws ecr describe-images --repository-name django-todo --region ap-southeast-2
```

If your application image or tag is different, update the Deployment
manifest in the later section.

------------------------------------------------------------------------

# Part A --- Persistent storage with Amazon EBS

## 4. Create or confirm the Kubernetes namespace

``` cmd
kubectl get namespace django-todo
```

If it does not exist:

``` cmd
kubectl create namespace django-todo
```

## 5. Associate the cluster's IAM OIDC provider

IRSA uses the EKS cluster's OIDC issuer to allow Kubernetes
ServiceAccounts to assume IAM roles.

Get the issuer URL:

``` cmd
aws eks describe-cluster --name my-new-cluster --region ap-southeast-2 --query "cluster.identity.oidc.issuer" --output text
```

Associate the OIDC provider with IAM:

``` cmd
eksctl utils associate-iam-oidc-provider --cluster my-new-cluster --region ap-southeast-2 --approve
```

If it is already associated, `eksctl` may report that it already exists.
That is fine.

You can check the issuer again with the first command. The provider ID
is the part after `/id/` in the URL.

## 6. Create the IAM role for the EBS CSI driver

The EBS CSI controller needs AWS permissions to create, attach, detach,
and manage EBS volumes. Do not give these permissions to the Django
application's ServiceAccount.

Create the IAM ServiceAccount and role with `eksctl`:

``` cmd
eksctl create iamserviceaccount --name ebs-csi-controller-sa --namespace kube-system --cluster my-new-cluster --region ap-southeast-2 --role-name AmazonEKS_EBS_CSI_DriverRole --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy --approve
```

This command creates/configures: - IAM role
`AmazonEKS_EBS_CSI_DriverRole` - A trust relationship for the cluster's
OIDC provider and the `kube-system/ebs-csi-controller-sa`
ServiceAccount - Attachment of AWS managed policy
`AmazonEBSCSIDriverPolicy` - Kubernetes ServiceAccount
`ebs-csi-controller-sa` with the IAM role annotation

Verify the role:

``` cmd
aws iam get-role --role-name AmazonEKS_EBS_CSI_DriverRole
```

Verify the ServiceAccount:

``` cmd
kubectl get serviceaccount ebs-csi-controller-sa -n kube-system -o yaml
```

The ServiceAccount should have an annotation similar to:

``` yaml
eks.amazonaws.com/role-arn: arn:aws:iam::010419734366:role/AmazonEKS_EBS_CSI_DriverRole
```

If `eksctl` reports that this IAM ServiceAccount already exists, inspect
it before retrying. Do not create duplicate IAM roles or ServiceAccounts
blindly.

## 7. Install the Amazon EBS CSI driver as an EKS add-on

Install the managed EKS add-on and associate it with the IAM role
created above:

``` cmd
aws eks create-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver --service-account-role-arn arn:aws:iam::010419734366:role/AmazonEKS_EBS_CSI_DriverRole --resolve-conflicts OVERWRITE
```

Wait for the add-on to become active:

``` cmd
aws eks describe-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver --query "addon.status" --output text
```

Expected status:

``` text
ACTIVE
```

Check the CSI pods:

``` cmd
kubectl get pods -n kube-system
kubectl get pods -n kube-system -l app=ebs-csi-controller
kubectl get pods -n kube-system -l app=ebs-csi-node
```

The controller and node plugin pods should become `Running`.

If the add-on already exists, do not run `create-addon` again. Inspect
it:

``` cmd
aws eks describe-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver
```

To update an existing add-on's role association, use `update-addon`
instead:

``` cmd
aws eks update-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver --service-account-role-arn arn:aws:iam::010419734366:role/AmazonEKS_EBS_CSI_DriverRole --resolve-conflicts OVERWRITE
```

## 8. Create the gp3 StorageClass

Create a file named `gp3-storageclass.yaml`:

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
kubectl apply -f gp3-storageclass.yaml
```

Verify:

``` cmd
kubectl get storageclass
kubectl describe storageclass gp3
```

Important: - `ebs.csi.aws.com` is the EBS CSI provisioner. -
`WaitForFirstConsumer` waits until a pod is scheduled before choosing
the EBS volume's Availability Zone. - `Retain` helps preserve the
underlying volume when the PVC is deleted. You must still manage
retained volumes and their costs manually. - `gp3` is the EBS volume
type.

## 9. Create a PersistentVolumeClaim

Create `django-todo-pvc.yaml`:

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

Apply it:

``` cmd
kubectl apply -f django-todo-pvc.yaml
```

Check it:

``` cmd
kubectl get pvc -n django-todo
kubectl describe pvc django-todo-pvc -n django-todo
```

Because the StorageClass uses `WaitForFirstConsumer`, the PVC may remain
`Pending` until a pod that uses it is scheduled. That is expected.

## 10. Mount the PVC in the Django Deployment

Create or update `django-todo-deployment.yaml`:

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
      containers:
        - name: django-todo
          image: 010419734366.dkr.ecr.ap-southeast-2.amazonaws.com/django-todo:v2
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

**Application configuration requirement:** the Django application must
write its SQLite database to `/var/lib/django/db.sqlite3` for this mount
to persist the database. Mounting a volume does not automatically move
an existing database file into that directory. Confirm the application's
SQLite `NAME` setting points to that path. If the application still
writes to a path inside the container image, that file will not be
persisted by this PVC.

Apply the Deployment:

``` cmd
kubectl apply -f django-todo-deployment.yaml
```

Check rollout and storage:

``` cmd
kubectl rollout status deployment/django-todo -n django-todo
kubectl get pods -n django-todo -o wide
kubectl get pvc -n django-todo
kubectl get pv
```

Once the pod is scheduled, the PVC should become `Bound`. An EBS volume
is provisioned for it.

Check the mounted directory:

``` cmd
kubectl exec deployment/django-todo -n django-todo -- ls -la /var/lib/django
```

If the database file exists there:

``` cmd
kubectl exec deployment/django-todo -n django-todo -- ls -l /var/lib/django/db.sqlite3
```

## 11. Create a Service to access the application

Create `django-todo-service.yaml`:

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
    - port: 80
      targetPort: 8000
      protocol: TCP
```

Apply and wait for the external hostname:

``` cmd
kubectl apply -f django-todo-service.yaml
kubectl get svc django-todo-service -n django-todo
```

When `EXTERNAL-IP` displays an AWS load balancer hostname, open it in a
browser using `http://` unless you have configured TLS.

------------------------------------------------------------------------

# Part B --- AWS Secrets Manager access from Kubernetes using IRSA

## 12. Create a secret in AWS Secrets Manager

Create a secret in the AWS Console: 1. Open **AWS Secrets Manager** in
`ap-southeast-2`. 2. Choose **Store a new secret**. 3. Choose **Other
type of secret** for a custom JSON secret. 4. Add the key/value pairs
required by your application. 5. Set a name, for example
`django-todo/database`. 6. Create the secret. 7. Copy the complete
secret ARN. It includes a generated suffix.

Do not commit secret values to GitHub or put them in Kubernetes YAML
files.

You can inspect the secret metadata (not its value) using:

``` cmd
aws secretsmanager describe-secret --secret-id django-todo/database --region ap-southeast-2
```

## 13. Create an IAM permissions policy for the secret

The policy grants only `secretsmanager:GetSecretValue` on the one
secret. Use the exact ARN returned by `describe-secret` or shown in the
console.

Example `django-todo-secrets-policy.json` (replace the ARN if your
secret has a different suffix):

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-southeast-2:010419734366:secret:django-todo/database-kOIsBn"
    }
  ]
}
```

Create the policy:

``` cmd
aws iam create-policy --policy-name DjangoTodoSecretsPolicy --policy-document file://django-todo-secrets-policy.json
```

If the policy already exists, `create-policy` will fail because IAM
policy names must be unique within the account. In that case, inspect
and update the existing policy rather than creating another one.

## 14. Create the IRSA IAM role and trust policy

The role trust policy is different from the permissions policy: -
**Trust policy** says which Kubernetes ServiceAccount may assume the
role. - **Permissions policy** says which AWS actions that role may
perform.

Get the OIDC issuer URL:

``` cmd
aws eks describe-cluster --name my-new-cluster --region ap-southeast-2 --query "cluster.identity.oidc.issuer" --output text
```

For this lab, the current issuer is:

``` text
https://oidc.eks.ap-southeast-2.amazonaws.com/id/F5C1510E25BB04AEA28A7132602BA75E
```

Create `django-todo-irsa-trust.json`:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::010419734366:oidc-provider/oidc.eks.ap-southeast-2.amazonaws.com/id/F5C1510E25BB04AEA28A7132602BA75E"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.ap-southeast-2.amazonaws.com/id/F5C1510E25BB04AEA28A7132602BA75E:sub": "system:serviceaccount:django-todo:django-todo-sa",
          "oidc.eks.ap-southeast-2.amazonaws.com/id/F5C1510E25BB04AEA28A7132602BA75E:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

**Important:** if you create a new cluster, the OIDC provider ID will be
different. Replace the provider ID in all three locations in the trust
policy with the ID from your own cluster's issuer URL.

Create the role:

``` cmd
aws iam create-role --role-name DjangoTodoSecretsRole --assume-role-policy-document file://django-todo-irsa-trust.json
```

Attach the permissions policy created in the previous step. Use your
account ID and policy ARN:

``` cmd
aws iam attach-role-policy --role-name DjangoTodoSecretsRole --policy-arn arn:aws:iam::010419734366:policy/DjangoTodoSecretsPolicy
```

Verify:

``` cmd
aws iam get-role --role-name DjangoTodoSecretsRole
aws iam list-attached-role-policies --role-name DjangoTodoSecretsRole
```

If the role already exists, update its trust policy instead of creating
it again:

``` cmd
aws iam update-assume-role-policy --role-name DjangoTodoSecretsRole --policy-document file://django-todo-irsa-trust.json
```

## 15. Create the Kubernetes ServiceAccount for the application

Create `django-todo-sa.yaml`:

``` yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: django-todo-sa
  namespace: django-todo
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::010419734366:role/DjangoTodoSecretsRole
```

Apply and verify:

``` cmd
kubectl apply -f django-todo-sa.yaml
kubectl get serviceaccount django-todo-sa -n django-todo -o yaml
```

## 16. Attach the ServiceAccount to the Deployment

Add `serviceAccountName` under `spec.template.spec` in the Deployment:

``` yaml
spec:
  template:
    spec:
      serviceAccountName: django-todo-sa
      containers:
        - name: django-todo
          # keep the rest of your existing container configuration
```

The field belongs under the pod template's `spec`, not under
`containers`.

Apply the updated Deployment:

``` cmd
kubectl apply -f django-todo-deployment.yaml
kubectl rollout status deployment/django-todo -n django-todo
```

Verify that the pod receives the IRSA environment variables:

``` cmd
kubectl exec deployment/django-todo -n django-todo -- printenv AWS_ROLE_ARN
kubectl exec deployment/django-todo -n django-todo -- printenv AWS_WEB_IDENTITY_TOKEN_FILE
```

Expected values:

``` text
arn:aws:iam::010419734366:role/DjangoTodoSecretsRole
/var/run/secrets/eks.amazonaws.com/serviceaccount/token
```

## 17. Test AWS identity from a temporary pod

This test uses the AWS CLI container and the same ServiceAccount. It
does not require AWS access keys in the pod.

``` cmd
kubectl run secrets-identity -n django-todo --rm -it --restart=Never --image=public.ecr.aws/aws-cli/aws-cli:latest --overrides="{\"apiVersion\":\"v1\",\"spec\":{\"serviceAccountName\":\"django-todo-sa\"}}" -- sts get-caller-identity
```

The returned ARN should contain:

``` text
assumed-role/DjangoTodoSecretsRole/
```

This confirms that the pod assumed the intended IAM role.

## 18. Test reading the secret from a temporary pod

Run:

``` cmd
kubectl run secrets-read -n django-todo --rm -it --restart=Never --image=public.ecr.aws/aws-cli/aws-cli:latest --overrides="{\"apiVersion\":\"v1\",\"spec\":{\"serviceAccountName\":\"django-todo-sa\"}}" -- secretsmanager get-secret-value --secret-id django-todo/database --region ap-southeast-2 --query SecretString --output text
```

This prints the secret value in the terminal. Do not paste the output
into GitHub, screenshots, chat, or logs. For a safer check, omit
`--query SecretString --output text` and inspect only the metadata
returned by AWS.

`--rm` removes the temporary pod after the command finishes.

**What this proves:** the pod uses the Kubernetes ServiceAccount, IRSA
exchanges its projected OIDC token for temporary AWS credentials, and
the IAM role can call Secrets Manager for the permitted secret.

**What this does not prove:** it does not make Django automatically load
the secret. The application must explicitly retrieve it (for example,
through the AWS SDK) or use a separate secrets integration. This lab's
CLI pod test is only an access test.

------------------------------------------------------------------------

## 19. Verification checklist

Run these commands to check the main resources:

``` cmd
kubectl get nodes
kubectl get pods -n kube-system
kubectl get storageclass
kubectl get pvc -n django-todo
kubectl get pv
kubectl get pods -n django-todo -o wide
kubectl get svc -n django-todo
kubectl get serviceaccount django-todo-sa -n django-todo
aws eks describe-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver --query "addon.status" --output text
aws iam list-attached-role-policies --role-name AmazonEKS_EBS_CSI_DriverRole
aws iam list-attached-role-policies --role-name DjangoTodoSecretsRole
```

Expected results: - EKS worker nodes are `Ready`. - EBS CSI add-on is
`ACTIVE`. - CSI controller/node pods are `Running`. - StorageClass `gp3`
exists. - PVC is `Bound` after a consumer pod is scheduled. - Django pod
is `Running`. - Service has a load balancer hostname when provisioned. -
IRSA identity test returns an assumed-role ARN for
`DjangoTodoSecretsRole`. - Secrets Manager retrieval succeeds for the
secret ARN allowed by the role's policy.

------------------------------------------------------------------------

## 20. Troubleshooting

### PVC remains Pending

With `WaitForFirstConsumer`, a PVC can remain pending until a pod
references it. Check:

``` cmd
kubectl describe pvc django-todo-pvc -n django-todo
kubectl describe pod -n django-todo
kubectl get pods -n kube-system
```

### EBS CSI add-on is not ACTIVE

Check add-on status and health:

``` cmd
aws eks describe-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver
kubectl get pods -n kube-system
kubectl logs -n kube-system deployment/ebs-csi-controller
```

Also verify the `ebs-csi-controller-sa` ServiceAccount annotation and
that the IAM role has `AmazonEBSCSIDriverPolicy` attached.

### Pod cannot assume the IRSA role

Check: 1. OIDC provider is associated with the current cluster. 2. The
role trust policy uses the current cluster's OIDC provider ID. 3. The
`sub` condition exactly matches
`system:serviceaccount:django-todo:django-todo-sa`. 4. The `aud`
condition is `sts.amazonaws.com`. 5. The Deployment uses
`serviceAccountName: django-todo-sa`. 6. The ServiceAccount annotation
contains the correct role ARN.

Commands:

``` cmd
kubectl get serviceaccount django-todo-sa -n django-todo -o yaml
kubectl get deployment django-todo -n django-todo -o yaml
aws iam get-role --role-name DjangoTodoSecretsRole
```

### AccessDenied when reading the secret

Verify that the IAM role has `DjangoTodoSecretsPolicy` attached and that
the policy Resource is the exact ARN of the intended secret, including
its generated suffix. If the secret uses a customer-managed KMS key, the
role may also need narrowly scoped `kms:Decrypt` permission for that
key.

### ImagePullBackOff

Check that the image URI and tag are correct and that the EKS worker
nodes can pull from ECR:

``` cmd
kubectl describe pod -n django-todo
aws ecr describe-images --repository-name django-todo --region ap-southeast-2
```

------------------------------------------------------------------------

## 21. Cleanup and cost awareness

AWS resources can continue to incur charges even when the application is
not being used. In particular, EKS clusters, EC2 worker nodes, load
balancers, EBS volumes, snapshots, NAT gateways, and public IPv4
addresses may incur costs.

Before deleting anything, decide whether you need to preserve the
database.

If you only want to remove the application workload and Service:

``` cmd
kubectl delete deployment django-todo -n django-todo
kubectl delete service django-todo-service -n django-todo
```

If you delete the PVC, the `Retain` reclaim policy is intended to retain
the PV/EBS volume. The retained volume may continue to cost money and
needs separate review in the EC2 console. Do not delete the PVC or EBS
volume if you need the data.

To remove the EBS CSI add-on (only after removing workloads that use EBS
volumes and when you no longer need the driver):

``` cmd
aws eks delete-addon --cluster-name my-new-cluster --region ap-southeast-2 --addon-name aws-ebs-csi-driver
```

Do not delete the EBS CSI IAM role, application IRSA role, EBS volumes,
or cluster until you have confirmed they are no longer needed. Deleting
an IAM role does not delete the EBS volume; deleting a PVC with `Retain`
does not automatically delete the retained EBS volume.

------------------------------------------------------------------------

## 22. Important security notes

-   Never commit AWS access keys, secret values, `.env` files containing
    credentials, private keys, or kubeconfig credentials to GitHub.
-   Rotate any credential that has been exposed in a terminal recording,
    screenshot, chat, or public repository.
-   Keep the Secrets Manager IAM policy scoped to the exact secret ARN
    and only the actions required.
-   Keep the EBS CSI driver role separate from the Django application's
    IRSA role.
-   Do not use the EKS node IAM role as a shortcut for application
    secret access.
-   The example database secret in this lab is not automatically used by
    the current SQLite configuration. The running Django app uses SQLite
    unless its settings are explicitly configured for another database.
-   The EBS CSI driver provisions storage; it does not itself configure
    Django's SQLite database path.
