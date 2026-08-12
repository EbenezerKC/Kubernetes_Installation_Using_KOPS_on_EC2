# Kubernetes
Creating this repo with an intent to show how to Install Kubernetes using KOPS on EC2. This is a work-in-progress repo.

## Kubernetes Installation Using KOPS on EC2

### Create an EC2 instance or use your personal laptop.
Login to EC2 instance

Dependencies required 

1. Python3
2. AWS CLI
3. kubectl

###  Install dependencies


Add the new Kubernetes repository:
```
sudo apt-get update
sudo apt-get install -y ca-certificates curl apt-transport-https

```

```
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

```

```
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

```
sudo apt-get update
sudo apt-get install -y kubectl

```

### Provide the below permissions to your IAM user. If you are using the admin user, the below permissions are available by default

1. AmazonEC2FullAccess
2. AmazonS3FullAccess
3. IAMFullAccess
4. AmazonVPCFullAccess

### Install AWS CLI (Ubuntu 24.04 compatible):

```
sudo snap install aws-cli --classic
```
```
export PATH="$PATH:/home/ubuntu/.local/bin/"
```
### Set up AWS CLI on EC2 or Laptop with the Access key and Security Access key

```
AWS configure
```

### Install KOPS 

Run these commands on Ubuntu EC2 Instance:

```
cd ~
```
Then download the latest Linux AMD64 kOps binary:


```
curl -Lo kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
```
Make it executable:

```
chmod +x kops
```

Move it into your system path:

```
sudo mv kops /usr/local/bin/kops
```
Verify the installation:

```
kops version
```

Check if kubectl is missing: 

```
kubectl version --client
```
You can install it with:
```
curl -Lo kubectl https://dl.k8s.io/release/$(curl -s -L https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
```
Make it executable and move to path:
```
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```



## Kubernetes Cluster Installation 

Please follow the steps carefully and read each command before executing.

### Create S3 bucket for storing the KOPS objects, you can change the bucket name to any nme of your choice.

```
aws s3api create-bucket --bucket kops-eben-storage --region us-east-1
```
### Generate an SSH key if you don't already have one

kOps requires an SSH key for the cluster setup. The kOps documentation recommends having an SSH key available before creating the cluster.

check:
```
ls ~/.ssh
```

If you don't have id_rsa and id_rsa.pub, then create:
```
ssh-keygen -t rsa -b 4096
```
You can press Enter through the prompts to accept the defaults.

Then verify:
```
ls ~/.ssh/id_rsa.pub
```

### Set your kOps state store

You can explicitly set it:
```
export KOPS_STATE_STORE=s3://kops-eben-storage
```

To verify:
```
echo $KOPS_STATE_STORE
```


### Create the cluster 

```
kops create cluster --name=demok8scluster.k8s.local --state=s3://kops-abhi-storage --zones=us-east-1a --node-count=1 --node-size=t2.micro --master-size=t2.micro  --master-volume-size=8 --node-volume-size=8
```

After creation, run:
```
kops get clusters
```

### Important: Edit the configuration as there are multiple resources created which won't fall into the free tier.

```
kops edit cluster myfirstcluster.k8s.local
```

Step 12: Build the cluster

```
kops update cluster --name demok8scluster.k8s.local --yes
```
Finally,
```
kops validate cluster --wait 10m
```


This will take a few minutes to create............



Then:
```
kubectl get nodes
```

After a few mins, run the below command to verify the cluster installation.

```
kops validate cluster demok8scluster.k8s.local
```

### The official workflow is essentially create → update → validate → kubectl get nodes.
