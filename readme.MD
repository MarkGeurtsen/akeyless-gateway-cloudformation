# Akeyless Gateway on AWS (CloudFormation)

## Overview

This project provides a single AWS CloudFormation template to deploy an **Akeyless Gateway** on Amazon EC2 behind **Amazon CloudFront**.

The template automates:

* Creation of an EC2 instance running Amazon Linux 2023
* Creation of an IAM Role and Instance Profile for AWS IAM authentication
* Installation of Docker, Docker Compose, and Git
* Cloning the Akeyless Gateway Docker Compose repository
* Automatic configuration of `gateway.env`
* Deployment of the Gateway using Docker Compose
* Creation of a CloudFront distribution providing HTTPS access to the Gateway
* Restricting Gateway access to CloudFront using the AWS-managed CloudFront origin-facing prefix list

The resulting architecture is:

```
Internet
     │
HTTPS (443)
     │
CloudFront
     │
HTTP (8000)
     │
Akeyless Gateway (Docker)
     │
Amazon EC2
```

---

# Prerequisites

Before deploying, ensure you have:

* AWS CLI configured
* Permissions to create:

  * CloudFormation stacks
  * IAM Roles
  * Lambda Functions
  * EC2 instances
  * Security Groups
  * CloudFront distributions
* An Akeyless account
* An AWS IAM Auth Method configured in Akeyless

---

# CloudFormation Parameters

| Parameter           | Description                                                    |
| ------------------- | -------------------------------------------------------------- |
| ClusterName         | Name of the Akeyless Gateway cluster                           |
| GatewayAccessId     | Access ID of the AWS IAM Auth Method                           |
| DelegatedAccessId   | Access ID that the Gateway will impersonate                    |
| DelegatedAccessName | Friendly name for delegated access (default: `akeyless admin`) |
| GatewayAccessType   | Authentication type (default: `aws_iam`)                       |
| InstanceType        | EC2 instance type (default: `t3.medium`)                       |
| KeyName             | Optional EC2 Key Pair. Leave blank if using Session Manager.   |

---

# IAM Role

The template creates an EC2 IAM Role that:

* Can be assumed by EC2
* Enables AWS Systems Manager
* Can be used by Akeyless AWS IAM Authentication
* Includes permissions for AWS Secrets Manager Multi-Vault Governance

Inline policy:

```
akeyless-multi-vault-governance-aws-sm
```

---

# Deployment

Deploy using:

```bash
aws cloudformation deploy \
  --stack-name akeyless-gateway \
  --template-file akeyless-gateway-cloudfront.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    ClusterName="AWS GW using CFS" \
    GatewayAccessId="<Gateway Access ID>" \
    DelegatedAccessId="<Delegated Access ID>"
```

---

# What the Template Does

During provisioning the EC2 instance automatically:

1. Updates Amazon Linux
2. Installs Docker
3. Installs Git
4. Installs Docker Compose
5. Clones:

```
https://github.com/akeylesslabs/docker-compose.git
```

into:

```
/home/ec2-user/akeyless-gateway
```

6. Updates the Gateway configuration

```
CLUSTER_NAME
GATEWAY_ACCESS_ID
GATEWAY_ACCESS_TYPE
ENABLE_TLS_CONFIGURE
ALLOWED_ACCESS_PERMISSIONS
```

7. Comments out

```
GATEWAY_ACCESS_KEY
```

8. Starts the Gateway

```
docker compose --profile gateway up -d
```

---

# CloudFront

CloudFront is configured to:

* Accept HTTPS traffic on port 443
* Forward requests to the EC2 instance on HTTP port 8000
* Disable caching
* Forward all HTTP methods
* Use the EC2 public hostname as the origin

---

# Security

The EC2 Security Group allows:

| Port | Source                                       |
| ---- | -------------------------------------------- |
| 22   | Anywhere (optional, for SSH)                 |
| 8000 | CloudFront managed origin-facing prefix list |

The Gateway itself is never exposed directly over HTTPS.

---

# Outputs

The stack exports:

* Gateway IAM Role ARN
* Default VPC
* Default Subnet
* CloudFront Prefix List ID
* EC2 Instance ID
* EC2 Public DNS
* EC2 Public IP
* CloudFront Domain
* Gateway HTTPS URL

---

# Accessing the Gateway

After deployment completes, the Gateway is available at:

```
https://<CloudFrontDomain>
```

The URL is also available as the CloudFormation output:

```
GatewayHttpsUrl
```

---

# Logging

Bootstrap logs are written to:

```
/var/log/akeyless-bootstrap.log
```

Cloud-init output is available in:

```
/var/log/cloud-init-output.log
```

---

# Troubleshooting

### Check Docker

```bash
sudo systemctl status docker
```

### Check bootstrap logs

```bash
sudo cat /var/log/akeyless-bootstrap.log
```

### Check Gateway containers

```bash
docker ps
```

### View Gateway logs

```bash
docker compose logs
```

---

# Notes

* The template automatically discovers the default VPC and subnet.
* The CloudFront origin-facing managed prefix list is automatically discovered.
* If no EC2 Key Pair is provided, the instance can be accessed using AWS Systems Manager Session Manager.
* CloudFormation waits for the bootstrap process to complete before marking the EC2 resource as successfully created.
# akeyless-gateway-cloudformation
