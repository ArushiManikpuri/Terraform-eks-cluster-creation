# Terraform EKS Demo

This project provisions an **Amazon EKS cluster** and a managed node group using Terraform.

> Source guide: `EKS-Demo-Guide.md`

## Architecture

- 1 VPC (`10.0.0.0/16`)
- 2 public subnets across 2 Availability Zones
- Internet Gateway + route table for outbound internet
- EKS control plane
- EKS managed node group with autoscaling

## Project Structure

```text
terraform-eks/
├── main.tf
├── variables.tf
├── outputs.tf
├── network.tf
├── eks.tf
├── eks-workers.tf
└── EKS-Demo-Guide.md
```

## Prerequisites

- Terraform installed
- AWS CLI installed and configured (`aws configure`)
- kubectl installed
- AWS account permissions for VPC, IAM, EKS, EC2

## Quick Start

```bash
terraform init
terraform plan
terraform apply
```

After cluster creation:

```bash
aws eks update-kubeconfig --region us-east-1 --name eks-cluster
kubectl get nodes
kubectl get pods --all-namespaces
```

## Test Workload (Nginx)

```bash
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=ClusterIP
kubectl port-forward service/nginx 8080:80
curl http://localhost:8080
```

## Cleanup

```bash
kubectl delete deployment nginx
kubectl delete service nginx
terraform destroy
```

## Key Terraform Concepts Used

- `count` for creating multiple similar resources
- `cidrsubnet()` to derive subnet CIDR blocks
- `data "aws_availability_zones"` to fetch AZs dynamically
- IAM role policy attachments using AWS managed policy ARNs

## Notes

- This setup is demo-friendly and educational.
- For production, use private subnets, least-privilege IAM, and separate IAM roles for cluster and nodes.
