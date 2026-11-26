
# AWS VPC Deployment Using CloudFormation

![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![CloudFormation](https://img.shields.io/badge/Infrastructure-CloudFormation-orange)
![IaC](https://img.shields.io/badge/Infrastructure-as--Code-blue)
![Status](https://img.shields.io/badge/Deployment-Successful-green)

## Project Overview

This project demonstrates the automated provisioning of an Amazon Virtual Private Cloud (VPC) using AWS CloudFormation, YAML, and AWS CLI.

The objective is to establish a repeatable, isolated cloud networking foundation using Infrastructure as Code (IaC), while applying principles of configuration integrity, infrastructure automation, and cloud security.

## Project Objectives

- Provision a custom AWS VPC using CloudFormation.
- Define a private IPv4 address space using CIDR notation.
- Enable DNS resolution and DNS hostnames.
- Validate infrastructure templates before deployment.
- Verify deployed resources using AWS CLI and AWS Console.
- Apply security-focused infrastructure management practices.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure provisioning |
| Amazon VPC | Cloud network isolation |
| AWS CLI | Deployment and resource verification |
| YAML | Infrastructure template definition |
| Visual Studio Code | Template development |
| Windows PowerShell | Command-line execution |
| Git and GitHub | Version control and documentation |

## Architecture

```mermaid
flowchart TD
    A[Cloud Engineer] --> B[VS Code - vpc.yaml]
    B --> C[AWS CLI - PowerShell]
    C --> D[AWS CloudFormation]
    subgraph AWS["AWS Region: us-east-2"]
        D --> E["Amazon VPC: 10.0.0.0/16"]
        E --> F[DNS Support Enabled]
        E --> G[DNS Hostnames Enabled]
    end
```

## VPC Configuration

| Property | Configuration |
|---|---|
| VPC Name | jotega-cloudformation-vpc |
| Stack Name | vpc-stack |
| AWS Region | us-east-2 - Ohio |
| IPv4 CIDR Block | 10.0.0.0/16 |
| Total IPv4 Address Space | 65,536 |
| DNS Support | Enabled |
| DNS Hostnames | Enabled |
| Instance Tenancy | Default |
| Default VPC | No |
| Deployment Status | CREATE_COMPLETE |
| VPC State | Available |

## CloudFormation Template

File: `vpc.yaml`

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: 'CloudFormation template to deploy an AWS VPC'

Resources:
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: '10.0.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: jotega-cloudformation-vpc
```

## Prerequisites

- An active AWS account.
- AWS CLI installed and configured.
- Appropriate IAM permissions for CloudFormation and VPC provisioning.
- Visual Studio Code or another text editor.

## Deployment Instructions

### 1. Validate the CloudFormation Template

```powershell
aws cloudformation validate-template --template-body file://vpc.yaml --region us-east-2
```

Validation result:

```json
{
    "Parameters": [],
    "Description": "CloudFormation template to deploy an AWS VPC"
}
```

### 2. Deploy the CloudFormation Stack

```powershell
aws cloudformation create-stack --stack-name vpc-stack --template-body file://vpc.yaml --region us-east-2
```

### 3. Wait for Deployment Completion

```powershell
aws cloudformation wait stack-create-complete --stack-name vpc-stack --region us-east-2
```

### 4. Verify Stack Status

```powershell
aws cloudformation describe-stacks --stack-name vpc-stack --region us-east-2 --query "Stacks[0].StackStatus" --output text
```

Result:

```text
CREATE_COMPLETE
```

### 5. Verify VPC Creation

```powershell
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=jotega-cloudformation-vpc" --region us-east-2 --output table --no-cli-pager
```

The VPC was successfully verified with the following attributes:

- CIDR Block: 10.0.0.0/16
- State: Available
- Default VPC: False
- Instance Tenancy: Default

### 6. Verify DNS Configuration

```powershell
$vpcId = aws ec2 describe-vpcs --filters "Name=tag:Name,Values=jotega-cloudformation-vpc" --region us-east-2 --query "Vpcs[0].VpcId" --output text

aws ec2 describe-vpc-attribute --vpc-id $vpcId --attribute enableDnsSupport --region us-east-2 --no-cli-pager

aws ec2 describe-vpc-attribute --vpc-id $vpcId --attribute enableDnsHostnames --region us-east-2 --no-cli-pager
```

Both DNS attributes returned `true`, confirming that the deployed configuration matched the CloudFormation template.

## AWS Console Verification

The VPC was independently verified through the AWS Management Console in the Ohio region.


## Troubleshooting

During template development, I encountered several YAML formatting issues:

- Missing spaces after key-value separators.
- Incorrect resource property indentation.
- Missing AWS resource type declaration.
- Incorrect tag formatting.

I resolved these issues by correcting the YAML structure, adding the required resource type, and validating the template before deployment.

The corrected template deployed successfully without a stack rollback.

## Cloud Security Considerations

Coming from a cybersecurity background, I approached this project with an emphasis on secure and consistent infrastructure provisioning.

### Network Isolation

A custom VPC establishes a logically isolated networking environment for AWS resources.

### Infrastructure Integrity

CloudFormation provides a declarative infrastructure definition that supports consistent and repeatable deployments.

### Configuration Management

Version-controlled infrastructure templates improve change visibility, reviewability, and operational accountability.

### Least Privilege

Infrastructure deployment should be performed using IAM identities with only the permissions required for the intended operation.

### Infrastructure Drift

Managing infrastructure through CloudFormation helps establish a desired configuration baseline. Drift detection can identify supported resources that have been modified outside the stack.

### Security Validation

Template validation was performed before deployment, followed by independent verification of the deployed VPC and DNS attributes.

Template validation alone does not guarantee that an infrastructure configuration is secure.

## Deployment Results

- [x] CloudFormation template created.
- [x] YAML syntax issues resolved.
- [x] Template validation successful.
- [x] CloudFormation stack deployed.
- [x] CREATE_COMPLETE status confirmed.
- [x] VPC availability verified.
- [x] DNS support verified.
- [x] DNS hostnames verified.
- [x] AWS Console verification completed.

## Lessons Learned

This project reinforced the importance of:

- Understanding YAML syntax and resource definitions.
- Validating infrastructure templates before deployment.
- Automating cloud networking through Infrastructure as Code.
- Independently verifying deployed infrastructure.
- Maintaining consistent and reviewable configurations.
- Establishing network isolation as a foundation for cloud security.

## Future Enhancements

The current project provisions the VPC foundation only.

Future enhancements will include:

- Multi-Availability Zone architecture.
- Public and private subnets.
- Internet Gateway and NAT Gateways.
- Custom route tables.
- Security Groups and Network ACLs.
- VPC Flow Logs for network monitoring.
- VPC endpoints for private service connectivity.
- Evaluation of VPC Block Public Access.
- Automated infrastructure drift detection.
- Infrastructure security scanning.
- CI/CD integration for infrastructure deployment.

These enhancements have not yet been implemented.

## Resource Cleanup

To avoid leaving unused infrastructure in the AWS account, the VPC can be removed through its CloudFormation stack.

```powershell
aws cloudformation delete-stack --stack-name vpc-stack --region us-east-2
```

Verify stack deletion:

```powershell
aws cloudformation wait stack-delete-complete --stack-name vpc-stack --region us-east-2
```

Only perform cleanup when the VPC is no longer required and dependent resources have been removed.

## Project Structure

```text
AWS-CloudFormation-VPC/
├── README.md
├── vpc.yaml
└── vpc-deployment.png
```

## Conclusion

This project demonstrates the successful automation of AWS networking infrastructure using CloudFormation.

It establishes a foundation for building secure, scalable, and highly available cloud architectures while reinforcing Infrastructure as Code, configuration management, and security-focused engineering practices.

## Author

**Julius Otega**

Cybersecurity | Cloud Engineering | DevSecOps

- GitHub: https://github.com/jotega2000

---

Building secure, scalable, and resilient cloud infrastructure through automation and security-first engineering.
