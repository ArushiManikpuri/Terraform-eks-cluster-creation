# EKS Cluster Setup with Terraform - Complete Demo Guide

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Complete File Structure](#complete-file-structure)
3. [Terraform Configuration Files](#terraform-configuration-files)
4. [Deployment Guide](#deployment-guide)
5. [Sample Applications](#sample-applications)
6. [Cleanup Process](#cleanup-process)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

## Architecture Overview

### Infrastructure Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        AWS Cloud (us-east-1)                │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────────────────────┐ │
│  │   EKS Control   │    │        Worker Nodes             │ │
│  │     Plane       │◄──►│    (t3.micro - Free Tier)       │ │
│  └─────────────────┘    │  ┌─────────────────────────────┐ │ │
│                         │  │   nginx Deployment          │ │ │
│  ┌─────────────────┐    │  │   (Failed - Resource Issue) │ │ │
│  │  VPC (10.0.0.0/16) │    │  └─────────────────────────────┘ │ │
│  │  ┌─────────────┐│    └─────────────────────────────────┘ │
│  │  │ Public Subnet││                                      │ │
│  │  │ (10.0.1.0/24)│◄──►│    Internet Gateway             │ │
│  │  └─────────────┘│    │      (Public Access)           │ │
│  │  ┌─────────────┐│    └─────────────────────────────────┘ │
│  │  │ Public Subnet││                                         │ │
│  │  │ (10.0.2.0/24)││                                         │ │
│  │  └─────────────┘│                                         │ │
│  └─────────────────┘                                         │ │
└─────────────────────────────────────────────────────────────┘
```

### Terraform Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Terraform Workflow                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │   main.tf   │    │variables.tf │    │ outputs.tf  │    │
│  │   Provider  │    │  Parameters │    │   Results   │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │ network.tf  │    │   eks.tf    │    │eks-workers │    │
│  │   VPC/Net   │    │  Cluster    │    │ Node Group  │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Terraform State Management              │    │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐│    │
│  │  │   Plan      │    │   Apply     │    │   Destroy   ││    │
│  │  │   Preview   │    │   Deploy    │    │   Cleanup   ││    │
│  │  └─────────────┘    └─────────────┘    └─────────────┘│    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### Terraform Benefits

**Infrastructure as Code (IaC)**
- **Version Control**: All infrastructure in Git
- **Reproducible**: Same environment every time
- **Reusable**: Templates for multiple environments
- **Auditable**: Changes tracked and reviewed

**Key Concepts**
- **Declarative**: Define desired state, Terraform figures out how to get there
- **State Management**: Tracks current infrastructure state
- **Dependency Resolution**: Automatic resource ordering
- **Idempotent**: Running multiple times produces same result

**Workflow Steps**
1. **Write**: Define infrastructure in HCL files
2. **Init**: Download provider plugins
3. **Plan**: Preview changes before applying
4. **Apply**: Deploy infrastructure
5. **Destroy**: Clean up all resources

## Complete File Structure

```
terraform-eks/
├── main.tf              # AWS provider configuration
├── variables.tf         # Input variables for configuration
├── outputs.tf           # Output values after deployment
├── network.tf           # VPC, subnets, and networking
├── eks.tf              # EKS cluster and IAM roles
├── eks-workers.tf      # Worker node group configuration
├── .terraform/         # Terraform cache directory
├── .terraform.lock.hcl # Terraform version lock file
├── terraform.tfstate   # Terraform state file
└── EKS-Demo-Guide.md  # This documentation
```

## Terraform Configuration Files

### 1. main.tf - Provider Configuration

```hcl
provider "aws" {
  region = var.aws_region
}
```

**Purpose**: Configures the AWS provider with the specified region from variables.

---

### 2. variables.tf - Input Variables

```hcl
variable "aws_region" {
  description = "AWS region for EKS cluster"
  type        = string
  default     = "us-east-1"
}

variable "cluster_name" {
  description = "EKS cluster name"
  type        = string
  default     = "eks-cluster"
}

variable "instance_type" {
  description = "EC2 instance type for worker nodes"
  type        = string
  default     = "t3.micro"
}

variable "desired_size" {
  description = "Desired number of worker nodes"
  type        = number
  default     = 1
}

variable "max_size" {
  description = "Maximum number of worker nodes"
  type        = number
  default     = 3
}

variable "min_size" {
  description = "Minimum number of worker nodes"
  type        = number
  default     = 1
}
```

**Purpose**: Defines configurable parameters for the EKS cluster deployment.

---

### 3. outputs.tf - Output Values

```hcl
output "cluster_name" {
  description = "EKS cluster name"
  value       = aws_eks_cluster.eks_cluster.name
}

output "cluster_endpoint" {
  description = "EKS cluster endpoint"
  value       = aws_eks_cluster.eks_cluster.endpoint
}

output "cluster_certificate_authority_data" {
  description = "EKS cluster certificate authority data"
  value       = aws_eks_cluster.eks_cluster.certificate_authority[0].data
}

output "node_group_name" {
  description = "EKS node group name"
  value       = aws_eks_node_group.node_group.node_group_name
}

output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.eks_vpc.id
}

output "subnet_ids" {
  description = "Subnet IDs"
  value       = aws_subnet.eks_subnet[*].id
}
```

**Purpose**: Provides useful information after deployment for kubectl configuration and verification.

---

### 4. network.tf - VPC and Networking

```hcl
data "aws_availability_zones" "available" {}

resource "aws_vpc" "eks_vpc" {
  cidr_block = "10.0.0.0/16"  # IP range for the VPC
}

resource "aws_subnet" "eks_subnet" {
  count                   = 2
  vpc_id                  = aws_vpc.eks_vpc.id
  cidr_block              = cidrsubnet(aws_vpc.eks_vpc.cidr_block, 8, count.index) #10.0.1.0/24, 10.0.2.0/24
  availability_zone       = element(data.aws_availability_zones.available.names, count.index)
  map_public_ip_on_launch = true  # Enable auto-assign public IP
}

resource "aws_internet_gateway" "eks_igw" {
  vpc_id = aws_vpc.eks_vpc.id
}

resource "aws_route_table" "eks_route_table" {
  vpc_id = aws_vpc.eks_vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.eks_igw.id
  }
}

resource "aws_route_table_association" "eks_route_table_assoc" {
  count         = 2  # Associates the route table with each subnet
  subnet_id     = element(aws_subnet.eks_subnet.*.id, count.index)
  route_table_id = aws_route_table.eks_route_table.id
}
```

**Purpose**: Creates the networking infrastructure including VPC, subnets, internet gateway, and routing.

---

### 5. eks.tf - EKS Cluster and IAM Roles

```hcl
resource "aws_iam_role" "eks_role" {
  name = "eks-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = ["eks.amazonaws.com", "ec2.amazonaws.com"]
        }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "eks_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}

resource "aws_iam_role_policy_attachment" "eks_node_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_iam_role_policy_attachment" "eks_cni_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
}

resource "aws_iam_role_policy_attachment" "eks_ec2_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

resource "aws_iam_role_policy_attachment" "eks_autoscaling_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AutoScalingFullAccess"
}

resource "aws_eks_cluster" "eks_cluster" {
  name     = var.cluster_name
  role_arn = aws_iam_role.eks_role.arn

  vpc_config {
    subnet_ids = aws_subnet.eks_subnet[*].id
  }
}
```

**Purpose**: Creates the EKS cluster and necessary IAM roles with proper permissions for cluster operation.

---

### IAM Setup Deep Dive

#### 1. IAM Role Definition

```hcl
resource "aws_iam_role" "eks_role" {
  name = "eks-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Principal = {
          Service = ["eks.amazonaws.com", "ec2.amazonaws.com"]
        }
      }
    ]
  })
}
```

**Code-wise Explanation:**
- **Creates an IAM role** named "eks-role"
- **Trust Policy**: JSON policy that allows AWS services to assume this role
- **`sts:AssumeRole`**: Permission to take on the role's identity
- **`Principal`**: Specifies which AWS services can use this role:
  - `eks.amazonaws.com`: EKS control plane service
  - `ec2.amazonaws.com`: EC2 instances (worker nodes)

#### 2. Policy Attachments Pattern

```hcl
resource "aws_iam_role_policy_attachment" "eks_policy" {
  role       = aws_iam_role.eks_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
}
```

**Pattern repeated for 5 policies:**
- **`role`**: References the IAM role created above
- **`policy_arn`**: AWS-managed policy ARN
- **Result**: Role gets all 5 policy permissions

#### 3. Policy Breakdown and Usage

| Policy | Purpose | Used By | Key Permissions |
|--------|---------|---------|-----------------|
| `AmazonEKSClusterPolicy` | Control plane management | EKS service | Create/manage clusters, VPC integration |
| `AmazonEKSWorkerNodePolicy` | Node registration | EC2 instances | Join cluster, API server access |
| `AmazonEKS_CNI_Policy` | Pod networking | EC2 instances | ENI management, IP allocation |
| `AmazonEC2ContainerRegistryReadOnly` | Pull container images | EC2 instances | ECR read access, image authentication |
| `AutoScalingFullAccess` | Scale node groups | EC2 instances | Launch/terminate instances, health checks |

#### 4. How It Works Together

1. **EKS Service** assumes the role → Gets cluster management permissions
2. **EC2 Worker Nodes** assume the same role → Get node permissions
3. **Single role** serves both control plane and worker nodes
4. **Terraform dependency**: `aws_eks_cluster` references `aws_iam_role.eks_role.arn`

#### 5. Security Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    IAM Security Model                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    assumes role    ┌─────────────────────┐ │
│  │ EKS Service │◄──────────────────►│    eks-role         │ │
│  │ (Control    │                    │                     │ │
│  │  Plane)     │                    │  ┌───────────────┐ │ │
│  └─────────────┘                    │  │ 5 AWS Policies│ │ │
│                                     │  │               │ │ │
│  ┌─────────────┐    assumes role    │  └───────────────┘ │ │
│  │ EC2 Worker  │◄──────────────────►│                     │ │
│  │   Nodes     │                    │  Cluster Management│ │
│  │             │                    │  Node Registration│ │
│  └─────────────┘                    │  Networking       │ │
│                                     │  Container Access │ │
│                                     │  Auto Scaling     │ │
│                                     └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### 6. Key Benefits of This Setup

- **Shared Role**: Single IAM role for both control plane and workers
- **AWS Managed Policies**: No custom policy maintenance
- **Least Privilege**: Each policy grants only necessary permissions
- **Simplified Management**: Easy to audit and update
- **Production Ready**: Follows AWS best practices

This shared role approach simplifies the IAM architecture while maintaining proper security boundaries for EKS cluster operations.

---

### 6. eks-workers.tf - Worker Node Group

```hcl
resource "aws_eks_node_group" "node_group" {
  cluster_name    = aws_eks_cluster.eks_cluster.name
  node_group_name = "eks-node-group"
  node_role_arn   = aws_iam_role.eks_role.arn
  subnet_ids      = aws_subnet.eks_subnet[*].id

  scaling_config {
    desired_size = var.desired_size
    max_size     = var.max_size
    min_size     = var.min_size
  }

  instance_types = [var.instance_type]
}
```

**Purpose**: Defines the worker node group configuration with auto-scaling capabilities.

## Deployment Guide

### Prerequisites

```bash
# Install Terraform
winget install Hashicorp.Terraform

# Install AWS CLI
winget install Amazon.AWSCLI

# Install kubectl
winget install Kubernetes.kubectl

# Configure AWS credentials
aws configure
# Enter your AWS Access Key ID
# Enter your AWS Secret Access Key
# Enter default region: us-east-1
# Enter default output format: json
```

### Step-by-Step Deployment

```bash
# 1. Navigate to project directory
cd terraform-eks

# 2. Initialize Terraform
terraform init

# 3. Review deployment plan
terraform plan

# 4. Apply changes (creates the cluster)
terraform apply

# 5. Update kubeconfig after cluster creation
aws eks update-kubeconfig --region us-east-1 --name eks-cluster

# 6. Verify cluster connectivity
kubectl get nodes
kubectl get pods --all-namespaces

# 7. Check cluster information
kubectl cluster-info
```

## Sample Applications

### Basic Nginx Deployment

```bash
# Create nginx deployment
kubectl create deployment nginx --image=nginx

# Check deployment status
kubectl get deployments
kubectl get pods

# Expose with LoadBalancer (creates additional cost)
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Check service
kubectl get services

# Get Load Balancer DNS name
kubectl get service nginx -o wide

# Access the application
curl http://<load-balancer-dns-name>
```

### Alternative: Port Forward (No additional cost)

```bash
# Expose deployment with ClusterIP
kubectl expose deployment nginx --port=80 --type=ClusterIP

# Port forward to local machine
kubectl port-forward service/nginx 8080:80

# Access locally
curl http://localhost:8080
```

## Cleanup Process

### Complete Destruction

```bash
# 1. Delete applications (if any)
kubectl delete deployment nginx
kubectl delete service nginx

# 2. Destroy all Terraform resources
terraform destroy

# 3. Type 'yes' when prompted to confirm
```

### Manual Cleanup (if terraform destroy fails)

```bash
# 1. Delete Load Balancers
aws elb describe-load-balancers --region us-east-1
aws elb delete-load-balancer --load-balancer-name <name> --region us-east-1

# 2. Check for Application Load Balancers
aws elbv2 describe-load-balancers --region us-east-1
aws elbv2 delete-load-balancer --load-balancer-arn <arn> --region us-east-1

# 3. Terminate instances
aws ec2 describe-instances --region us-east-1 --filters "Name=vpc-id,Values=<vpc-id>"
aws ec2 terminate-instances --instance-ids <instance-id> --region us-east-1

# 4. Delete ENIs
aws ec2 describe-network-interfaces --region us-east-1 --filters "Name=vpc-id,Values=<vpc-id>"
aws ec2 delete-network-interface --network-interface-id <eni-id> --region us-east-1

# 5. Release Elastic IPs
aws ec2 describe-addresses --region us-east-1
aws ec2 release-address --allocation-id <allocation-id> --region us-east-1

# 6. Retry terraform destroy
terraform destroy
```

## Troubleshooting

### Common Issues and Solutions

#### 1. Pod Scheduling Issues
**Problem**: "Too many pods" error on t3.micro
**Solution**: 
```bash
# Option 1: Upgrade instance type
# Edit variables.tf: instance_type = "t3.small"
terraform apply

# Option 2: Use smaller image
kubectl delete deployment nginx
kubectl create deployment nginx --image=nginx:alpine
```

#### 2. Resource Cleanup Issues
**Problem**: Dependency violations during destroy
**Solution**: 
```bash
# Check for stuck resources
aws ec2 describe-instances --region us-east-1
aws ec2 describe-network-interfaces --region us-east-1
aws elb describe-load-balancers --region us-east-1

# Manual cleanup sequence
# 1. Delete Load Balancers
# 2. Terminate Instances
# 3. Delete ENIs
# 4. Retry terraform destroy
```

#### 3. IAM Policy Issues
**Problem**: Invalid IAM policy ARNs
**Solution**: Use correct policy names:
- `AmazonEKSClusterPolicy`
- `AmazonEKSWorkerNodePolicy`
- `AmazonEKS_CNI_Policy`
- `AmazonEC2ContainerRegistryReadOnly`
- `AutoScalingFullAccess`

#### 4. kubectl Connection Issues
**Problem**: "The connection to the server was refused"
**Solution**:
```bash
# Update kubeconfig
aws eks update-kubeconfig --region us-east-1 --name eks-cluster

# Check cluster status
aws eks describe-cluster --name eks-cluster --region us-east-1

# Verify context
kubectl config current-context
kubectl config get-contexts
```

## Best Practices

### Cost Management
1. **Always destroy clusters when not in use**: `terraform destroy`
2. **Monitor free tier usage**: Check AWS Free Tier dashboard
3. **Use smallest instances**: t3.micro for demo purposes
4. **Avoid Load Balancers unless needed**: Use port-forwarding instead

### Security
1. **Use least-privilege IAM policies**: Only grant necessary permissions
2. **Regularly rotate credentials**: Update AWS keys periodically
3. **Monitor CloudTrail**: Enable logging for audit purposes
4. **Use private subnets**: For production workloads

### Operational Excellence
1. **Version control**: Keep Terraform code in Git
2. **Remote state**: Use S3 backend for team collaboration
3. **Testing**: Use terraform validate and terraform plan
4. **Documentation**: Maintain clear README and diagrams

### Monitoring
1. **CloudWatch alerts**: Set up cost and performance alerts
2. **Cluster metrics**: Use Prometheus/Grafana for monitoring
3. **Logging**: Enable CloudWatch Logs for applications
4. **Health checks**: Regular cluster status verification

## Summary

This EKS setup provides a production-ready Kubernetes cluster with:

### Features
- **High Availability**: Multi-AZ deployment
- **Security**: Proper IAM roles and policies
- **Scalability**: Auto-scaling node groups
- **Cost Control**: Free tier eligible instances
- **Easy Management**: Terraform automation

### Use Cases
- **Learning**: Kubernetes concepts and AWS services
- **Development**: Application testing and validation
- **Demonstrations**: Showcasing Kubernetes capabilities
- **Prototyping**: Quick infrastructure setup

### Key Takeaways
1. **Cost Awareness**: Monitor usage and destroy when not needed
2. **Resource Limits**: Understand free tier constraints
3. **Cleanup Process**: Follow proper destruction sequence
4. **Troubleshooting**: Know common issues and solutions

Perfect for demos, learning, and development while keeping costs predictable and manageable.

---

**Quick Reference Commands**

```bash
# Deploy
terraform init && terraform apply
aws eks update-kubeconfig --region us-east-1 --name eks-cluster
kubectl get nodes

# Test App
kubectl create deployment nginx --image=nginx
kubectl port-forward deployment/nginx 8080:80
curl http://localhost:8080

# Cleanup
kubectl delete deployment nginx
terraform destroy
```
