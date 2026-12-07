## AWS Infrastructure Provisioning using Terraform & Jenkins CI/CD

### Overview

This project automates AWS infrastructure provisioning using Terraform and Jenkins CI/CD. It integrates GitHub with Jenkins to automatically trigger pipeline execution whenever code changes are pushed to the repository.

The pipeline follows Infrastructure as Code (IaC) best practices by validating Terraform configurations, generating execution plans, and requiring manual approval before applying infrastructure changes.

Infrastructure state is securely stored in an Amazon S3 backend, enabling centralized state management and supporting collaboration.

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Git Push| B[GitHub Repository]
    B -->|Webhook Trigger| C[Jenkins Server on EC2]
    C --> D[Terraform CI/CD Pipeline]
    D --> E[Terraform Init]
    E --> F[Terraform Validate]
    F --> G[Terraform Format Check]
    G --> H[Terraform Plan]
    H --> I{Manual Approval}
    I -->|Approved| J[Terraform Apply]
    I -->|Rejected| K[Pipeline Aborted]
    J --> L[AWS EC2 Instance]
    C --> M[IAM Role]
    M -->|Secure AWS Authentication| J
    E --> N[S3 Remote State]
    H --> N
    J --> N
```

---

## 🚀 Project Objectives

* Automate AWS infrastructure provisioning using Terraform.
* Implement CI/CD automation using Jenkins.
* Integrate GitHub with Jenkins using webhooks.
* Implement Infrastructure as Code (IaC) best practices.
* Store Terraform state remotely using Amazon S3.
* Use IAM roles for secure AWS authentication.
* Implement manual approval before infrastructure deployment.
* Reduce manual infrastructure provisioning effort.

---

## Project Structure


```text
  AWS-Infra-through-Terraform-with-Jenkins-CICD/
│
├── Terraform-drift-detection
│   ├── Jenkinsfile.drift
├── Jenkinsfile
├── README.md
├── .gitignore
│
└── terraform/
    ├── main.tf
    ├── provider.tf
    ├── variables.tf
    ├── output.tf
    └── .terraform.lock.hcl
```

---

## 🛠️ Technologies Used

* AWS EC2 ---------- Hosting Jenkins and provisioning infrastructure
* AWS IAM ---------- Secure authentication and authorization
* AWS S3  ---------- Remote Terraform state storage
* Terraform -------- Infrastructure as Code
* Jenkins ---------- CI/CD pipeline automation
* GitHub ----------- Source code management
* GitHub Webhooks -- Automated pipeline triggering
* Ubuntu 24.04 ----- Operating system
---

## Infrastructure Provisioned

The project provisions an AWS EC2 instance using Terraform.

#### EC2 Configuration
---
* Cloud Provider: AWS
* Region: ap-south-1 (Mumbai)   // Choose according to your region
* Operating System: Ubuntu 24.04 LTS
* Instance Type: t2.micro
* Provisioning Tool: Terraform
* Resource Management: Infrastructure as Code
---
Terraform dynamically retrieves the latest Ubuntu 24.04 AMI using a data source.

<img width="1307" height="547" alt="Terraform-jen 4" src="https://github.com/user-attachments/assets/9c1547c9-3f77-4d0b-9a05-25d968a27737" />


### ⚙️ CI/CD Pipeline Workflow

The Jenkins pipeline automates the Terraform workflow through the following stages:

#### 1. Checkout
Retrieves the source code from the GitHub repository.

#### 2. Terraform Version Check
Verifies the installed Terraform version.

#### 3. AWS Authentication
Validates AWS authentication using the IAM role attached to the Jenkins EC2 instance.
```
aws sts get-caller-identity
```
This eliminates the need to store AWS Access Keys and Secret Keys in Jenkins.

#### 4. Terraform Init
Initializes the Terraform working directory and configures the remote backend.
```
terraform init
```

#### 5. Terraform Validate
Validates the Terraform configuration files for syntax and configuration errors.
```
terraform validate
```

#### 6. Terraform Format Check
Checks whether Terraform configuration files follow standard formatting.
```
terraform fmt -check -recursive
```

#### 7. Terraform Plan
Generates an execution plan to preview infrastructure changes before deployment.
```
terraform plan
```

#### 8. Manual Approval
Jenkins pauses the pipeline and waits for manual approval before proceeding with infrastructure changes.
This provides an additional safety mechanism to review the Terraform plan before applying changes.

#### 9. Terraform Apply
After approval, Terraform applies the previously generated execution plan.
```
terraform apply
```

#### 10. Terraform Outputs
Displays the output values of the provisioned infrastructure, such as:

* EC2 Instance ID
* Public IP Address
* Instance Type

### Security Best Practices Implemented

* AWS authentication using IAM roles instead of hardcoded credentials.
* Least-privilege IAM permissions.
* Terraform remote state stored in Amazon S3.
* S3 bucket versioning enabled.
* S3 public access blocked.
* Infrastructure changes reviewed through Terraform Plan.
* Manual approval before Terraform Apply.
* Sensitive Terraform files excluded from Git using .gitignore.

### Terraform Remote State Management
Terraform state is stored remotely in an Amazon S3 bucket.

#### Backend Configuration
```
backend "s3" {
  bucket       = "**bucket-name**"
  key          = "terraform/terraform.tfstate"
  region       = "***region**"
  use_lockfile = true
}
```

<img width="1090" height="562" alt="Terraform-jen 6" src="https://github.com/user-attachments/assets/10c4aa6f-97f9-45d9-87c2-27c175a3a96b" />


#### Benefits of Remote State

* Centralized state management.
* State accessible across different environments.
* Prevents state loss from local machine failures.
* Supports state locking to prevent concurrent modifications.
* Enables collaboration between team members.

### Prerequisites
Before running the project, ensure the following tools are installed and configured:
* AWS Account
* EC2 instance with Jenkins installed
* Terraform installed on the Jenkins server
* AWS CLI installed
* IAM role attached to the Jenkins EC2 instance
* GitHub repository
* GitHub webhook configured with Jenkins


## 🔐 IAM Role Configuration for Jenkins EC2

Jenkins requires AWS permissions to provision and manage infrastructure through Terraform. Instead of storing AWS Access Keys and Secret Keys inside Jenkins, this project uses an **IAM Role attached to the Jenkins EC2 instance**.

This approach follows AWS security best practices by using temporary credentials provided automatically through the EC2 instance metadata service.

### Why IAM Role?

When Jenkins executes Terraform commands such as `terraform plan` and `terraform apply`, Terraform needs permission to communicate with AWS APIs.

An IAM role provides Jenkins with temporary AWS credentials automatically, eliminating the need to configure permanent access keys.

### How It Works

1. An IAM role is created with the required AWS permissions.
2. The IAM role is attached to the Jenkins EC2 instance through an instance profile.
3. Jenkins runs Terraform commands on the EC2 instance.
4. Terraform uses the AWS provider to communicate with AWS.
5. AWS automatically provides temporary credentials to the EC2 instance through the Instance Metadata Service (IMDS).
6. Terraform uses these temporary credentials to provision and manage AWS resources.

### Authentication Flow

```mermaid
flowchart TD
    A[Jenkins Pipeline] --> B[Terraform]
    B --> C[AWS Provider]
    C --> D[EC2 Instance Metadata Service]
    D --> E[IAM Role Attached to Jenkins EC2]
    E --> F[Temporary AWS Credentials]
    F --> G[AWS API]
    G --> H[Infrastructure Provisioning]
```

### IAM role with permissions

<img width="976" height="745" alt="Terraform-jen 5" src="https://github.com/user-attachments/assets/9667bc2b-748b-432f-8360-f2a09cdfb462" />

#### JenkinsTerraformEC2Policy
```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"ec2:DescribeImages",
				"ec2:DescribeInstances",
				"ec2:DescribeInstanceTypes",
				"ec2:DescribeAvailabilityZones",
				"ec2:DescribeRegions",
				"ec2:DescribeVpcs",
				"ec2:DescribeSubnets",
				"ec2:DescribeSecurityGroups",
				"ec2:DescribeNetworkInterfaces",
				"ec2:DescribeVolumes",
				"ec2:DescribeTags",
				"ec2:DescribeInstanceCreditSpecifications",
				"ec2:DescribeKeyPairs",
				"ec2:RunInstances",
				"ec2:TerminateInstances",
				"ec2:DescribeInstanceAttribute",
				"ec2:CreateTags",
				"ec2:DeleteTags",
				"ec2:StopInstances",
				"ec2:StartInstances"
			],
			"Resource": "*"
		}
	]
}
```

#### JenkinsTerraformS3StatePolicy
```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "ListTerraformStateBucket",
			"Effect": "Allow",
			"Action": [
				"s3:ListBucket"
			],
			"Resource": " **** arn ******",      // Attach your arn 
			"Condition": {
				"StringLike": {
					"s3:prefix": [
						"terraform/",
						"terraform/*"
					]
				}
			}
		},
		{
			"Sid": "ManageTerraformState",
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:PutObject"
			],
			"Resource": " ****** arn ******"      // arn of terraform statefile
		},
		{
			"Sid": "ManageTerraformLockFile",
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:PutObject",
				"s3:DeleteObject"
			],
			"Resource": " ***** arn  ****** "      // arn of terraform tfstate.tflock file
		}
	]
}
```
Permissions should follow the Principle of Least Privilege, granting only the permissions necessary for the pipeline to execute successfully.

### Verify AWS Authentication

To verify that Jenkins can authenticate with AWS, execute the following command on the Jenkins server:

```
aws sts get-caller-identity
```

#### Expected output:

```
{
    "UserId": "ROLE_SESSION_ID",
    "Account": "AWS_ACCOUNT_ID",
    "Arn": "arn:aws:sts::AWS_ACCOUNT_ID:assumed-role/JenkinsEC2TerraformRole/SESSION_NAME"
}
```
The output should show an assumed-role identity, confirming that the EC2 instance is using the attached IAM role.

#### Important: Your actual IAM role name may differ from JenkinsEC2TerraformRole, use as per your project setup, Also, the IAM role must have both infrastructure permissions and S3 backend permissions. The role is not automatically granted access to AWS simply because it is attached to EC2. You have go to the EC2 instance and modify the IAM permissions.

### Project Setup

#### Step 1: Clone the Repository

```
git clone https://github.com/Ankithasrao/AWS-Infra-through-Terraform-with-Jenkins-CICD.git
```

```
cd AWS-Infra-through-Terraform-with-Jenkins-CICD
```
#### Step 2: Configure AWS Authentication
Ensure the Jenkins EC2 instance has an IAM role with the required permissions to manage AWS infrastructure and access the Terraform state bucket.
```
aws sts get-caller-identity
```

#### Step 3: Initialize Terraform
```
cd terraform
terraform init
```

#### Step 4: Validate Configuration
```
terraform validate
```

#### Step 5: Check Formatting
```
terraform fmt -check -recursive
```

#### Step 6: Generate Terraform Plan
```
terraform plan
```

#### Step 7: Deploy Infrastructure
```
terraform apply
```
Review the execution plan and confirm the deployment when prompted.

<img width="1052" height="815" alt="Terraform-jen 1" src="https://github.com/user-attachments/assets/264078a1-d608-42c5-acfe-6a0fb01eb8af" />


<img width="727" height="757" alt="Terraform-jen 2" src="https://github.com/user-attachments/assets/695b5231-aea6-4741-b4dd-57326a4b0894" />


### Jenkins Configuration
#### Create a Jenkins Pipeline Job

* Open the Jenkins Dashboard.
* Click New Item.
* Enter a project name.
* Select Pipeline.
* Configure Pipeline to use Pipeline script from SCM.
* Select Git as the SCM.
* Enter the GitHub repository URL.
* Select the appropriate branch.
* Set the Script Path to:
  ```
  Jenkinsfile
  ```
* Save the configuration.

### GitHub Webhook Integration
GitHub webhook integration allows Jenkins to automatically trigger the pipeline whenever changes are pushed to the repository.

#### Configure GitHub Webhook
* Open the GitHub repository.
* Navigate to Settings → Webhooks.
* Click Add webhook.
* Enter the Jenkins webhook URL:
  ```
  http://<JENKINS_PUBLIC_IP>:8080/github-webhook/
  ```
* Select application/json as the content type.
* Select the push event.
* Save the webhook.
Whenever a developer pushes changes to GitHub, Jenkins automatically triggers the CI/CD pipeline.

<img width="977" height="542" alt="Terraform-jen 3" src="https://github.com/user-attachments/assets/f8c2ce1a-9b29-4627-98bb-7b9b9ae4e07a" />


### Cleanup
To destroy the infrastructure provisioned through Terraform:
```
terraform destroy
```
#### Note: Review the Terraform destruction plan carefully before confirming.Ensure that you are not destroying shared infrastructure or resources managed by other projects.


## BONUS - Automated Infrastructure Drift Detection using Scheduled Jenkins Jobs

#### Objective 
Detect manual changes made directly in AWS that cause the actual infrastructure to differ from the Terraform configuration.

##### For example:
```
Terraform Configuration
Instance Type: t2.micro
        |
        |  Desired state
        v
       AWS EC2
Instance Type: t2.small
        |
        v
     DRIFT DETECTED 🚨
```
Jenkins will periodically execute Terraform's plan command and notify us if drift is detected.

We will create a separate Jenkins job for drift detection rather than mixing it with our deployment pipeline.

#### Drift detection Jenkinsfile
We'll create a dedicated file in the repository:
```
Jenkinsfile.drift
```
Its logic will be:
```
pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-south-1'
        TF_IN_AUTOMATION  = 'true'
    }

    triggers {
        cron('H 2 * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Init') {
            steps {
                sh 'terraform init -input=false'
            }
        }

        stage('Drift Detection') {
            steps {
                script {
                    def result = sh(
                        script: 'terraform plan -input=false -detailed-exitcode',
                        returnStatus: true
                    )

                    if (result == 0) {
                        echo '✅ No infrastructure drift detected.'
                    } else if (result == 2) {
                        echo '🚨 Infrastructure drift or configuration changes detected!'
                    } else {
                        error('❌ Terraform plan failed. Check the logs.')
                    }
                }
            }
        }
    }
}
```

Jenkins pipeline scheduling syntax that automatically triggers a pipeline at a specified time using a cron expression.
```
triggers {
    cron('H 2 * * *')
}
```
Automatically run this Jenkins pipeline once every day, sometime during the 2 AM hour.

#### Understanding the five fields
Traditional cron syntax contains five fields:
```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 7)
│ │ │ │ │
│ │ │ │ │
* * * * *
```
In standard Linux cron, you normally use numbers or * for the minute.

Jenkins introduces H, which stands for Hash. Instead of every Jenkins job running at exactly the same minute, Jenkins calculates a consistent minute based on the job name.

##### Important: H does not mean random time every day. It's generally a consistent hashed time for that job.

#### Step 1: Create a new Jenkins job

* Open your Jenkins dashboard.
* Click New Item.
* Enter the job name:
  ```
  Terraform-Drift-Detection
  ```
* Select Pipeline.
* Click OK.

#### Configure the job to use GitHub
Pipeline script from SCM
```
https://github.com/YOUR_USERNAME/terraform-jenkins-aws-cicd.git
```
#### The most important setting is: Script Path: drift-detection/Jenkinsfile

#### Save and run the job

<img width="797" height="275" alt="Terraform-jen-drift 1" src="https://github.com/user-attachments/assets/c36f1c01-dc4f-4b92-b924-373ee1808b48" />


<img width="1152" height="742" alt="Terraform-jen-drift 2" src="https://github.com/user-attachments/assets/75dadf85-e83d-4b73-b533-5e8c03ae5be0" />

### ⚠️ Important design decision - This scheduled job will detect and report changes, but it will not execute terraform apply. If drift is detected, we'll review it and decide whether to revert the manual change or update the Terraform code.


### Future Enhancements 

* Email notifications for pipeline success and failure.
* Multi-environment deployment using Terraform workspaces.
* Automated infrastructure cost optimization.
* Integration with AWS CloudWatch monitoring.
