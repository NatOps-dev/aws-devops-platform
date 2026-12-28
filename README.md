# AWS DevOps Platform

## Project Overview

This project demonstrates the design and implementation of a cloud-based application deployment platform on Amazon Web Services (AWS), using Infrastructure as Code and CI/CD automation.

The goal is to build a secure, scalable, and cost-conscious deployment workflow while applying practical DevOps engineering principles.

## Technologies

- Amazon Web Services (AWS)
- Terraform
- Docker
- Amazon Elastic Container Registry (ECR)
- Amazon ECS with Fargate
- GitHub Actions
- AWS IAM
- Amazon CloudWatch

## Planned Architecture

GitHub → GitHub Actions → Docker → Amazon ECR → Amazon ECS Fargate → Application Load Balancer

CloudWatch will be used for monitoring and application logs.

## Project Objectives

- Provision AWS infrastructure using Terraform.
- Containerize an Nginx application using Docker.
- Store container images in Amazon ECR.
- Deploy the application using Amazon ECS Fargate.
- Automate deployment with GitHub Actions.
- Implement secure GitHub-to-AWS authentication using OIDC.
- Configure monitoring and logging.

## Project Structure

```text
aws-devops-platform/
├── application/
├── terraform/
│   ├── environments/
│   │   └── dev/
│   └── modules/
├── .github/
│   └── workflows/
├── docs/
└── README.md
```

## Project Status

Currently in the foundation and local environment setup phase. Infrastructure and deployment components will be added progressively.
