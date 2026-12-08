
# Project Title

### Hands-on Lab: Secure Terraform Deployment Using GitHub Actions + AWS OIDC

#### Tools:-
 - CI/CD - gitgub action
 - AWS EC2
 - Runner Labels:- self-hosted, linux, terraform.
 - AWS OIDC for authentication without access keys.
 - Terraform to create a private AWS S3 bucket.

#### Process

Step 1 :- Create Terraform code

Step 2 : Configure AWS OIDC

-  IAM - Identity Provider - Add Provider - OpenID Connect

        Configuration: -
        Provider URL :- https://token.actions.githubusercontent.com
        Audience:- sts.amazonaws.com


Step 3: Create an IAM role
 - RoleName:- GitHubActionsRole
 - Select Web identity and use the GitHub OIDC provider.

 - For this lab, assume your repository is:

        Organization:- amitarvindpatil
        Repository:github-actions
 - Attach IAM permissions (For this lab, attach a narrowly scoped S3 policy allowing Terraform to create, inspect, configure, and delete lab buckets.)

        {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Sid": "ManageLabBuckets",
                    "Effect": "Allow",
                    "Action": [
                    "s3:*"
                ],
                "Resource":"arn:aws:s3:::github-actions-terraform-lab-*" (bucket Name)
                }
            ]
        }



Step 4: GitHub Actions workflow

        https://github.com/amitarvindpatil/github-actions/blob/main/.github/workflows/terraform-secure-oidc-aws-example.yml

Step 5: Important: Configure Remote Terraform State

        terraform {
            backend "s3" {
            bucket = "my-terraform-state-bucket"
            key = "github-actions/terraform.tfstate"
            region = "ap-south-1"
            encrypt = true
            use_lockfile = true
            }
        }


 Step 6: Recommended EC2 Configuration

| Configuration | Value |
|---------------|-------|
| Cloud | AWS |
| Instance Type | t3.small |
| Operating System | Ubuntu 24.04 LTS |
| vCPU | 2 |
| RAM | 2 GB |
| Storage | 20 GB gp3 |
| Runner Group | Prod-Runners |
| Runner Labels | self-hosted, linux, terraform |
| Authentication | AWS OIDC |

Step 7: S/W Installation

    1. GitHub Actions self-hosted runner Settings → Actions → Runner groups
    2. Terraform CLI
    3. AWS CLI v2
    4. Git
    5. GitHub CLI (gh)


commands

    1. update server and install packages
    - sudo apt update
    - sudo apt upgrade -y
    - sudo apt install -y \
    curl \
    wget \
    unzip \
    git \
    jq \
    ca-certificates \
    gnupg

    2. Install Terraform
    - wget -O- https://apt.releases.hashicorp.com/gpg \
    | sudo gpg --dearmor \
    -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
    - echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
    | sudo tee /etc/apt/sources.list.d/hashicorp.list
    
    - sudo apt update
    - sudo apt install -y terraform
    - terraform version

    3. Install AWS CLI
    - curl -fsSL \
    "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
    -o awscliv2.zip

    - unzip awscliv2.zip

    - sudo ./aws/install
    - aws --version

    4. install GitHub CLI
    - gh pr comment "$PR_NUMBER" --body-file comment.md
    - sudo mkdir -p -m 755 /etc/apt/keyrings

    - wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg \
    | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null

    - sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg

    - echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
    | sudo tee /etc/apt/sources.list.d/github-cli.list

    - sudo apt update
    - sudo apt install -y gh

    5. Configure GitHub Self-Hosted Runner
    - amitarvindpatil/github-actions open repository
    - Navigate - Settings → Actions → Runners → New self-hosted runner
    - select Linux, x64
    - run mentioned command 
