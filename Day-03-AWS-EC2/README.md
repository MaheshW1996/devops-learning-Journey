# 🚀 Day 03 - AWS EC2 and Connecting Using MobaXterm

## Learning Objectives

- Understand cloud computing and AWS.
- Understand Amazon EC2 and its components.
- Create a virtual server using AWS EC2.
- Understand SSH and key pair authentication.
- Connect to an EC2 instance using MobaXterm.
- Practice basic Linux commands.
- Understand security and cost management.

---

## Topic 1: What is Cloud Computing?

### Definition

Cloud computing is the on-demand delivery of computing resources such as servers, storage, databases, networking, and software over the internet.

Instead of purchasing and maintaining physical servers, organizations can provision resources from cloud service providers.

### Benefits of Cloud Computing

1. **Cost Optimization** – Pay for the resources consumed.
2. **Scalability** – Increase or decrease resources based on demand.
3. **Flexibility** – Provision resources whenever required.
4. **High Availability** – Design applications across multiple locations.
5. **Automation** – Manage infrastructure using APIs and code.
6. **Faster Provisioning** – Create infrastructure within minutes.

### Traditional Infrastructure vs Cloud Infrastructure

| Traditional Infrastructure | Cloud Infrastructure |
|---|---|
| Physical server procurement | On-demand server provisioning |
| Higher upfront investment | Pay-as-you-go pricing |
| Manual hardware maintenance | Cloud provider manages hardware |
| Limited scalability | Flexible scalability |
| Longer provisioning time | Faster provisioning |

---

## Topic 2: What is AWS?

AWS stands for Amazon Web Services.

It is a cloud computing platform that provides computing, storage, networking, databases, security, monitoring, and other cloud services.

### Important AWS Services for DevOps Engineers

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Virtual servers |
| Amazon S3 | Object storage |
| Amazon VPC | Virtual networking |
| AWS IAM | Identity and access management |
| Amazon EBS | Block storage |
| Amazon RDS | Managed relational databases |
| Amazon EKS | Managed Kubernetes |
| Amazon ECS | Container orchestration |
| AWS Lambda | Serverless computing |
| Amazon CloudWatch | Monitoring and logging |
| AWS CloudFormation | Infrastructure as Code |
| Amazon Route 53 | DNS management |
| Elastic Load Balancing | Traffic distribution |

---

## Topic 3: What is Amazon EC2?

### Definition

EC2 stands for Elastic Compute Cloud.

Amazon EC2 is an AWS service that provides resizable computing capacity in the cloud.

It allows users to create and manage virtual servers called EC2 instances.

### Why is it called Elastic?

EC2 allows organizations to increase or decrease computing capacity based on application requirements.

### Real-World Use Cases

- Hosting websites and applications.
- Creating development and testing environments.
- Hosting Jenkins servers.
- Running CI/CD agents.
- Running Docker containers.
- Installing DevOps tools.
- Executing automation scripts.

---

## Topic 4: Important Components of EC2

| Component | Explanation |
|---|---|
| AMI | Amazon Machine Image used to launch an instance |
| Instance Type | Determines CPU, memory and computing capacity |
| Key Pair | Public and private keys used for authentication |
| Security Group | Virtual firewall controlling network traffic |
| EBS Volume | Persistent block storage |
| VPC | Logically isolated virtual network |
| Subnet | IP address range within a VPC |
| Public IP | Supports communication over the internet |
| Private IP | Supports communication within private networks |
| IAM Role | Provides permissions to access AWS services |

### Common EC2 Instance Families

| Family | Category | Use Case |
|---|---|---|
| T | Burstable general purpose | Learning and small workloads |
| M | General purpose | Balanced workloads |
| C | Compute optimized | CPU-intensive applications |
| R | Memory optimized | Memory-intensive applications |
| I | Storage optimized | Storage-intensive applications |
| P / G | Accelerated computing | Machine learning and graphics |

---

## Topic 5: AWS Regions and Availability Zones

### AWS Region

A Region is a geographical area where AWS operates its cloud infrastructure.

### Availability Zone

An Availability Zone consists of one or more discrete data centers within an AWS Region.

Multiple Availability Zones help organizations design highly available and fault-tolerant applications.

### Examples of AWS Regions

| Region | Region Code |
|---|---|
| Mumbai | ap-south-1 |
| Hyderabad | ap-south-2 |
| Singapore | ap-southeast-1 |
| Northern Virginia | us-east-1 |
| Ireland | eu-west-1 |

---

## Topic 6: What is SSH?

SSH stands for Secure Shell.

It is a network protocol used to securely connect to and manage remote servers.

The default SSH port is TCP 22.

### SSH Authentication

- The public key is configured on the server.
- The private key is securely stored on the local computer.
- The private key is used to prove the user's identity.
- The private key is never transmitted to the server.

### What is a PEM File?

A PEM file is a file format commonly used to store cryptographic keys and certificates.

AWS allows users to obtain a private key in PEM format when creating an EC2 key pair.

Never share or upload private key files to GitHub.

---

## Topic 7: What is MobaXterm?

MobaXterm is a remote computing and terminal application for Windows.

It allows users to securely connect to remote Linux servers using SSH.

### Features of MobaXterm

- SSH remote connections.
- Linux terminal access.
- SFTP file transfers.
- Multiple terminal sessions.
- Saved connection profiles.
- Remote server administration.

---

## Topic 8: Hands-on Lab - Creating an AWS EC2 Instance

### Prerequisites

- AWS account.
- Internet connection.
- MobaXterm installed on Windows.
- Appropriate AWS permissions.

### Step 1: Log in to AWS Management Console

Open https://console.aws.amazon.com/

Search for EC2 and open the EC2 dashboard.

### Step 2: Select an AWS Region

Select Mumbai (ap-south-1) or another suitable region.

### Step 3: Launch an Instance

Click Launch instance.

Enter the instance name:

**devops-learning-server**

### Step 4: Select an AMI

Choose Amazon Linux 2023.

### Step 5: Select an Instance Type

Choose t3.micro or another suitable instance type.

Check AWS pricing and free usage eligibility before launching.

### Step 6: Create a Key Pair

Click Create new key pair.

| Configuration | Value |
|---|---|
| Key pair name | devops-learning-key |
| Key pair type | RSA |
| Private key format | .pem |

Save the private key securely on your local computer.

### Step 7: Configure Network Settings

- Select a VPC.
- Select a public subnet with an internet gateway route.
- Enable public IP assignment.
- Create or select a security group.

Configure the following inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |

Avoid allowing SSH access from 0.0.0.0/0.

### Step 8: Configure Storage

Select an EBS root volume suitable for the lab.

Example: 8 GiB gp3, if supported by the selected AMI.

### Step 9: Launch the Instance

Review the configuration and click Launch instance.

Wait until the instance is running and its status checks have passed.

### Step 10: Copy the Public IP Address

Select the EC2 instance and copy its Public IPv4 address.

---

## Topic 9: Connect to EC2 Using MobaXterm

### Step 1: Open MobaXterm

Launch MobaXterm on your Windows computer.

### Step 2: Create an SSH Session

Click Session and select SSH.

### Step 3: Configure Connection Details

| Configuration | Value |
|---|---|
| Remote Host | EC2 Public IPv4 address |
| Username | ec2-user |
| Port | 22 |

### Step 4: Configure Private Key

- Open Advanced SSH settings.
- Enable Use private key.
- Browse and select the downloaded PEM file.

### Step 5: Connect to the Server

Click OK to establish the SSH connection.

Verify the server's host key fingerprint when prompted.

After successful authentication, the Linux terminal will be displayed.

### Default Usernames for Common AMIs

| Operating System | Default Username |
|---|---|
| Amazon Linux | ec2-user |
| Ubuntu | ubuntu |
| Debian | admin (common Debian AMIs) |
| Red Hat Enterprise Linux | ec2-user (common AWS AMIs) |

Default usernames may vary depending on the AMI.

### Alternative SSH Connection

Use the following command from a terminal with an SSH client:

    ssh -i devops-learning-key.pem ec2-user@PUBLIC_IP

Replace PUBLIC_IP with the actual EC2 public IP address.

On Linux or macOS, restrict private key permissions before connecting:

    chmod 400 devops-learning-key.pem

---

## Topic 10: Basic Linux Commands

| Command | Purpose |
|---|---|
| whoami | Display current username |
| hostname | Display server hostname |
| pwd | Display current directory |
| ls | List files and directories |
| ls -la | List files with detailed information |
| cd | Change directory |
| mkdir | Create a directory |
| touch | Create an empty file |
| cat | Display file contents |
| uname -a | Display system information |
| df -h | Display disk usage |
| free -h | Display memory usage |
| uptime | Display system uptime |
| top | Monitor running processes |
| exit | Disconnect from the server |

### Hands-on Practice

    whoami
    hostname
    pwd
    ls -la
    cat /etc/os-release
    df -h
    free -h
    uptime

### Create a Practice Directory

    mkdir devops-practice
    cd devops-practice
    touch notes.txt
    echo "My DevOps Learning Journey" > notes.txt
    cat notes.txt

---

## Topic 11: EC2 Instance Lifecycle

| Instance State | Explanation |
|---|---|
| Pending | Instance is being initialized |
| Running | Instance is active |
| Stopping | Instance is preparing to stop |
| Stopped | Instance is powered off |
| Shutting-down | Instance is preparing for termination |
| Terminated | Instance is permanently terminated |

### Stop vs Reboot vs Terminate

| Action | Explanation |
|---|---|
| Stop | Powers off an EBS-backed instance |
| Start | Starts a stopped instance |
| Reboot | Restarts the operating system |
| Terminate | Permanently removes the instance |

An automatically assigned public IPv4 address may change after stopping and starting an instance.

Retained EBS volumes and other resources may continue to incur charges.

---

## Topic 12: Security Best Practices

1. Never share private keys.
2. Never upload PEM files to GitHub.
3. Restrict SSH access to trusted IP addresses.
4. Avoid exposing unnecessary ports.
5. Use IAM roles instead of hardcoded AWS credentials.
6. Follow the principle of least privilege.
7. Regularly update the operating system.
8. Enable EBS encryption.
9. Monitor infrastructure using CloudWatch.
10. Prefer AWS Systems Manager Session Manager for production access.
11. Enable MFA for AWS account access.

---

## Topic 13: Common Troubleshooting Scenarios

| Issue | Possible Cause | Solution |
|---|---|---|
| Connection timed out | Security group or network issue | Check port 22, public IP and routes |
| Permission denied | Incorrect key or username | Verify PEM file and username |
| Connection refused | SSH service unavailable | Check SSH service and instance health |
| Instance unreachable | Instance stopped or network issue | Check instance state and networking |
| Public IP changed | Instance stopped and restarted | Use the updated public IP |
| Unprotected private key | Incorrect file permissions | Restrict private key permissions |
| Disk full | Insufficient storage | Check and expand storage if required |

---

## Topic 14: Interview Questions and Answers

### Q1. What is Amazon EC2?

Amazon EC2 is an AWS service that provides resizable virtual computing capacity in the cloud.

### Q2. What is an AMI?

An Amazon Machine Image provides the information required to launch an EC2 instance, including its operating system and root volume template.

### Q3. What is a Security Group?

A security group is a stateful virtual firewall that controls inbound and outbound network traffic.

### Q4. What is the difference between Security Group and NACL?

| Security Group | Network ACL |
|---|---|
| Associated with network interfaces | Associated with subnets |
| Stateful | Stateless |
| Supports allow rules | Supports allow and deny rules |
| Return traffic automatically allowed | Return traffic must be explicitly allowed |

### Q5. What is the default SSH port?

TCP port 22.

### Q6. What is the difference between Public IP and Private IP?

A public IP supports internet communication when networking and security configurations allow it.

A private IP is used for communication within private networks.

### Q7. What is the difference between Stop and Terminate?

Stopping powers off an EBS-backed instance while preserving its EBS storage.

Terminating permanently deletes the instance. Attached EBS volumes may also be deleted depending on their configuration.

### Q8. How can EC2 securely access an S3 bucket?

Attach an IAM role through an instance profile with the required S3 permissions.

This allows applications to obtain temporary credentials without storing AWS access keys.

### Q9. How can you connect to EC2 without a PEM file?

AWS Systems Manager Session Manager allows secure access without traditional SSH key management when the required IAM permissions, SSM Agent and network connectivity are configured.

### Q10. How can we automate EC2 provisioning?

Using Infrastructure as Code tools such as Terraform or AWS CloudFormation.

These tools can be integrated with CI/CD pipelines to automate infrastructure provisioning.

---

## Topic 15: Lab Cleanup

After completing the hands-on exercise:

1. Disconnect from the EC2 instance.
2. Stop the instance if you plan to reuse it.
3. Terminate the instance if it is no longer required.
4. Check for unused EBS volumes and snapshots.
5. Release unused Elastic IP addresses.
6. Review the AWS Billing and Cost Management dashboard.

Stopping an instance does not necessarily eliminate all AWS charges.

---

## Key Takeaways

- AWS EC2 provides virtual servers in the cloud.
- AMIs provide instance launch information.
- Instance types determine computing capacity.
- Security groups control network traffic.
- SSH enables secure remote server access.
- MobaXterm simplifies Linux server administration.
- IAM roles provide secure access to AWS services.
- Terraform enables automated infrastructure provisioning.
- Security and cost management are essential DevOps responsibilities.

---

## Learning Resources

- Abhishek Veeramalla - DevOps YouTube Series
- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [AWS EC2 Getting Started](https://aws.amazon.com/ec2/getting-started/)
- [MobaXterm Official Website](https://mobaxterm.mobatek.net/)

---

**Learning | Practicing | Sharing 🚀**
