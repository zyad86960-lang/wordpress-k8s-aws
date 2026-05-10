# Deploying WordPress + MySQL on Kubernetes with AWS EBS & EFS

A hands-on Kubernetes project that deploys a WordPress site backed by MySQL on a self-managed cluster, using AWS EBS for database persistent storage and AWS EFS for shared WordPress file storage.

---

## Architecture

```
User (browser)
      │
      ▼
wordpress svc (LoadBalancer :80 → NodePort :32298)
      │
      ▼
wordpress Deployment (2 replicas — wordpress:php7.1-apache)
      │                        │
      ▼                        ▼
mysql-svc                wordpress-efs-pvc
(ClusterIP :3306)        (EFS — ReadWriteMany — 5Gi)
      │
      ▼
mysql-app Deployment (mysql:5.6)
      │
      ▼
mysql-pvc → PV (EBS — ReadWriteOnce — 5Gi)
```

---

## Project Structure

```
wordpress-project/
├── secret.yaml               # Opaque secret: mysql-pass (base64 password)
├── mysql-sc.yaml             # StorageClass → AWS EBS (ebs.csi.aws.com)
├── mysql-pvc.yaml            # PersistentVolumeClaim: mysql-pvc (5Gi RWO)
├── mysql-app.yaml            # Deployment: mysql:5.6, mounts mysql-pvc
├── mysql-svc.yaml            # Service: mysql-svc ClusterIP :3306
├── wordpress-sc.yaml         # StorageClass → AWS EFS (efs.csi.aws.com)
├── wordpress-pv.yaml         # PersistentVolume: wordpress-efs-pv (EFS handle)
├── wordpress-pvc.yaml        # PersistentVolumeClaim: wordpress-efs-pvc (5Gi RWX)
├── wordpress-app.yaml        # Deployment: wordpress:php7.1-apache, 2 replicas
└── wordpress-svc.yaml        # Service: wordpress LoadBalancer :80
```

---

## Prerequisites

### AWS Setup
1. Create an IAM user with the following policies:
   - `AmazonEBSCSIDriverPolicy`
   - `AmazonElasticFileSystemFullAccess`

2. Create an access key for that user

3. Create an IAM role with the same policies plus this inline EFS policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "elasticfilesystem:DescribeAccessPoints",
        "elasticfilesystem:DescribeFileSystems",
        "elasticfilesystem:DescribeMountTargets",
        "ec2:DescribeAvailabilityZones"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "elasticfilesystem:CreateAccessPoint",
      "Resource": "*",
      "Condition": {
        "StringLike": { "aws:RequestTag/efs.csi.aws.com/cluster": "true" }
      }
    },
    {
      "Effect": "Allow",
      "Action": "elasticfilesystem:TagResource",
      "Resource": "*",
      "Condition": {
        "StringLike": { "aws:ResourceTag/efs.csi.aws.com/cluster": "true" }
      }
    },
    {
      "Effect": "Allow",
      "Action": "elasticfilesystem:DeleteAccessPoint",
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/efs.csi.aws.com/cluster": "true" }
      }
    }
  ]
}
```

### Cluster Setup
- Kubernetes cluster (kubeadm) with 1 master + 2 worker nodes
- EBS CSI driver installed (`ebs.csi.aws.com`)
- EFS CSI driver installed (`efs.csi.aws.com`)
- AWS credentials stored as a Kubernetes secret in `kube-system`:

```bash
kubectl create secret generic <project-name> \
  --namespace kube-system \
  --from-literal "key_id=<AWS_ACCESS_KEY_ID>" \
  --from-literal "access_key=<AWS_SECRET_ACCESS_KEY>"
```

### EFS Setup (AWS Console)
1. Create a file system for WordPress
2. Create an access point on that file system:
   - Root directory path: `/wordpress`
   - POSIX User ID: `1000` / Group ID: `1000`
   - Root Owner User ID: `1000` / Group ID: `1000`
   - POSIX permissions: `777`
3. Update the EFS security group to allow NFS (port 2049) from your nodes

---

## Deployment Steps

### 1. Encode your password and create the secret
```bash
echo -n 'yourpassword' | openssl base64
# copy output into secret.yaml → data.password

kubectl apply -f secret.yaml
kubectl get secret
# NAME         TYPE     DATA   AGE
# mysql-pass   Opaque   1      20s
```

### 2. Deploy MySQL storage
```bash
kubectl apply -f mysql-sc.yaml
kubectl get sc
# NAME       PROVISIONER       VOLUMEBINDINGMODE      AGE
# mysql-sc   ebs.csi.aws.com   WaitForFirstConsumer   6s

kubectl apply -f mysql-pvc.yaml
kubectl get pvc
# NAME        STATUS    VOLUME   CAPACITY   AGE
# mysql-pvc   Pending                       20s
# (Pending is expected — EBS binds only when a pod claims it)
```

### 3. Deploy MySQL
```bash
kubectl apply -f mysql-app.yaml
kubectl get pods
# NAME                            READY   STATUS              AGE
# wordpress-mysql-dffcfcb-6cwd4   0/1     ContainerCreating   5s
# (EBS volume is being provisioned on AWS)

kubectl get pods
# NAME                            READY   STATUS    AGE
# wordpress-mysql-dffcfcb-6cwd4   1/1     Running   47s

kubectl get pvc
# NAME        STATUS   VOLUME                                     CAPACITY   ACCESS MODES
# mysql-pvc   Bound    pvc-67a5cf68-3568-4235-b552-c6b42228805a   5Gi        RWO

kubectl apply -f mysql-svc.yaml
kubectl get svc
# NAME              TYPE        CLUSTER-IP       PORT(S)    AGE
# mysql-svc         ClusterIP   10.101.144.152   3306/TCP   5s
```

### 4. Deploy WordPress storage (EFS)
```bash
kubectl apply -f wordpress-sc.yaml
kubectl apply -f wordpress-pv.yaml
kubectl get pv
# NAME               CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS
# wordpress-efs-pv   5Gi        RWX            Retain           Available

kubectl apply -f wordpress-pvc.yaml
kubectl get pvc
# NAME                STATUS   VOLUME             CAPACITY   ACCESS MODES
# mysql-pvc           Bound    pvc-67a5cf68-...   5Gi        RWO
# wordpress-efs-pvc   Bound    wordpress-efs-pv   5Gi        RWX
```

### 5. Deploy WordPress
```bash
kubectl apply -f wordpress-app.yaml
kubectl get pods
# NAME                            READY   STATUS    AGE
# wordpress-66ffbf64df-qdj5m      1/1     Running   6s
# wordpress-mysql-dffcfcb-6cwd4   1/1     Running   19m

# Scale to 2 replicas (EFS allows ReadWriteMany)
kubectl scale deploy wordpress --replicas=2
kubectl get deploy
# NAME              READY   UP-TO-DATE   AVAILABLE
# wordpress         2/2     2            2
# wordpress-mysql   1/1     1            1
```

### 6. Expose WordPress
```bash
kubectl apply -f wordpress-svc.yaml
kubectl get svc
# NAME              TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)
# wordpress         LoadBalancer   10.96.200.129    <pending>     80:32298/TCP
# wordpress-mysql   ClusterIP      10.101.144.152   <none>        3306/TCP
```

### 7. Access the site
```bash
# Get your node IP
kubectl get nodes -o wide

# Open in browser:
http://<NODE-IP>:32298
```

---

## Verify Everything is Connected

```bash
# All pods running
kubectl get pods -A

# PVCs bound
kubectl get pvc

# Service endpoints populated (not <none>)
kubectl get endpoints

# Check labels match between deployment and service
kubectl get pods --show-labels
```

---

## Key Concepts Demonstrated

| Concept | How It's Used |
|---|---|
| **Opaque Secret** | MySQL root password stored as base64, referenced by both deployments |
| **StorageClass** | Dynamic provisioning — EBS for MySQL, EFS for WordPress |
| **PersistentVolume** | Manually created PV for EFS using `volumeHandle` (fs-id::fsap-id) |
| **PersistentVolumeClaim** | MySQL uses `ReadWriteOnce`, WordPress uses `ReadWriteMany` |
| **ClusterIP Service** | MySQL never exposed to the internet — internal DNS only |
| **LoadBalancer Service** | WordPress exposed via NodePort when no cloud LB is available |
| **Horizontal scaling** | WordPress scaled to 2 replicas — only possible because EFS is shared |

---

## Lessons Learned

- Kubernetes label selectors are **case-sensitive** — `app: wordPress` and `app: wordpress` are different and will break service discovery
- EBS PVCs stay `Pending` until a pod is scheduled — this is expected with `WaitForFirstConsumer`
- EFS must have an access point with correct POSIX permissions and its security group must allow port 2049 from nodes
- The MySQL service name (`mysql-svc`) must exactly match `WORDPRESS_DB_HOST` in the WordPress deployment
- `spec.selector` on a Deployment is immutable — to fix a label, delete the deployment and recreate it

---

## Screenshots

> Add screenshots of:
> - `kubectl get pods -A` (all running)
> - `kubectl get pvc` (all Bound)
> - `kubectl get endpoints` (IPs populated)
> - WordPress setup screen in browser

---

## License

MIT
