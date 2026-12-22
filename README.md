# Container configuration studio

[**Launch interactive workbench**](https://smriti2303.github.io/smriti-portfolio/demos/lab/?project=docker) · [Original code](https://github.com/Smriti2303/Docker/tree/main) · [Portfolio](https://smriti2303.github.io/smriti-portfolio/)

## What it does

Generate Dockerfile configurations, choose non-root user and rehearse the lifecycle.

**Scope:** No container is launched or built from the website.

## Visual preview

[![Actual tested application interface](https://raw.githubusercontent.com/Smriti2303/smriti-portfolio/main/demos/lab/screenshots/docker.jpg)](https://smriti2303.github.io/smriti-portfolio/demos/lab/?project=docker)

Screenshot captured by the portfolio browser test workflow. Select it to launch the workbench.

## Run locally

No installation is needed for the browser workbench. From the repository root, run:

```bash
python -m http.server 8080
```

Open `http://localhost:8080/workbench/`. Reset sample restores the original fixtures. Toggle Theme to switch light/dark appearance. CSV exports neutralize spreadsheet formula prefixes.

```bash
node --test workbench/test.cjs
```

The tests cover shared data-processing functions. Responsive, interactive checks run in the [portfolio repository](https://github.com/Smriti2303/smriti-portfolio/actions).

## Original project documentation (archive)

# 🚀 Docker Experiment 10: Bakery Foundation Example on Windows 🍞

## Overview
This guide provides step-by-step instructions on setting up and using Packer to create a machine image (AMI) on AWS. It covers installation, configuration, and deployment on Windows.

## Prerequisites
Before starting, ensure you have:
- A Windows machine with administrator access.
- An AWS account with IAM credentials.
- Basic knowledge of AWS and PowerShell.

## Step 1: Install Required Tools

### 1.1 Install Packer
#### Step 1: Download Packer
- Open your browser and go to the [Packer Download Page](https://developer.hashicorp.com/packer/downloads).
- Download the latest Windows (64-bit) ZIP file.

#### Step 2: Extract Packer
- Navigate to the downloaded ZIP file.
- Right-click and select **Extract All...**
- Move `packer.exe` to `C:\packer` (Create this folder if it doesn’t exist).

#### Step 3: Add Packer to System PATH
- Open **Environment Variables** (Search for it in Windows).
- Click **Environment Variables** → Under **System Variables**, find **Path** → Click **Edit**.
- Click **New**, then add:
  ```
  C:\packer
  ```
- Click **OK** and close all windows.

#### Step 4: Verify Packer Installation
Open PowerShell and run:
```powershell
packer --version
```
✅ If successful, the Packer version will be displayed.
![Image](https://github.com/user-attachments/assets/f7c29313-1c60-46b3-b93b-f6c51171b7fc)

### 1.2 Install AWS CLI
#### Step 1: Download AWS CLI
- Go to the [AWS CLI Download Page](https://aws.amazon.com/cli/).
- Download and run the `AWSCLI.msi` installer.

#### Step 2: Install AWS CLI
- Follow the on-screen steps: **Next** → **Next** → **Finish**.
- Verify installation:
  ```powershell
  aws --version
  ```
  ✅ If successful, it should display something like: `aws-cli/2.x.x Windows/10`
![Image](https://github.com/user-attachments/assets/3ffbc5fb-f840-4d20-a08e-cc052c95dcdb)

### 1.3 Configure AWS CLI (5 minutes)
Run the following command in PowerShell:
```powershell
aws configure
```
Enter the following when prompted:
- **AWS Access Key ID:** `<Your AWS Key>`
- **AWS Secret Access Key:** `<Your AWS Secret>`
- **Default region name:** `us-east-1` (or your preferred region)
- **Default output format:** `json` (Press Enter)
✅ AWS CLI is now configured.
![Image](https://github.com/user-attachments/assets/e87ac149-fc1a-4f32-9b14-7a3a397566f8)

## Step 2: Create the Packer Template

### 2.1 Create the Packer HCL File
1. Open **Notepad** or **VS Code**.
2. Copy the following code into a new file:
```hcl
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = ">= 1.0.0"
    }
  }
}

variable "aws_region" {
  default = "us-east-1"
}

source "amazon-ebs" "python39" {
  ami_name      = "bakery-foundation-python39-${formatdate("YYYYMMDD-HHmmss", timestamp())}"
  instance_type = "t2.micro"
  region        = var.aws_region
  source_ami    = "ami-0a25f237e97fa2b5e"
  ssh_username  = "ubuntu"
}

build {
  sources = ["source.amazon-ebs.python39"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y python3.9 python3.9-venv python3.9-dev"
    ]
  }
}
```
3. Save the file as `bakery.pkr.hcl` in `C:\packer`.

### 2.2 Find a Valid Ubuntu AMI
Run the following AWS CLI command to get the latest Ubuntu AMI:
```powershell
aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*" --query "Images | sort_by(@, &CreationDate)[-1].ImageId" --output text
```
✅ Update `bakery.pkr.hcl` by replacing the `source_ami` with the new AMI ID:
```hcl
source "amazon-ebs" "python39" {
  source_ami = "ami-xxxxxxxxxxxxxxx"  # Replace with actual AMI ID
}
```
![Image](https://github.com/user-attachments/assets/624b4449-fffa-461a-b819-dbda5cd5a668)

## Step 3: Validate and Build the Image

### 3.1 Initialize and Validate Packer Template
Open PowerShell and navigate to `C:\packer`:
```powershell
cd C:\packer
```
Initialize Packer:
```powershell
packer init .
```
Validate the template:
```powershell
packer validate bakery.pkr.hcl
```
✅ Expected Output: `The configuration is valid.`
![Image](https://github.com/user-attachments/assets/0e88a287-5ae0-4d99-bb41-79e3c3f317d4)

### 3.2 Build the Machine Image
Run the following command:
```powershell
packer build bakery.pkr.hcl
```
![Image](https://github.com/user-attachments/assets/1be5bf7b-c58e-4f43-b8f8-f4526226e24f)

This will:
- Create a temporary EC2 instance.
- Install Python 3.9.
- Convert it into an Amazon Machine Image (AMI).
- Delete the temporary instance.

## Step 4: Deploy and Test the AMI

### 4.1 Find the AMI
1. Log in to [AWS Console](https://aws.amazon.com/console/).
2. Navigate to **EC2 → AMIs** (Set the region you used when creating the AMI).
3. Find the AMI named: `bakery-foundation-python39-timestamp`
<img width="737" alt="Image" src="https://github.com/user-attachments/assets/90b8bac1-0efd-4a2b-bef5-8c78fa2319b4" />

### 4.2 Launch an EC2 Instance with Your AMI
1. Go to **AWS EC2 Console**: [AWS EC2 Dashboard](https://console.aws.amazon.com/ec2/).
2. Click **Launch Instance** → **My AMIs** (Left Sidebar).
3. Search for your AMI and **Select It**.
4. Choose:
   - **Instance Type:** `t2.micro` (or higher, based on your needs).
   - **Key Pair:** Use an existing key or create a new one.
   - **Security Group:** Allow **SSH (port 22)** and other required ports.
5. Click **Launch! 🚀**
<img width="736" alt="Image" src="https://github.com/user-attachments/assets/2e453c09-37ad-4829-a349-46abcf2f45ca" />

### 4.3 Connect to the Instance
1. Get the Public IP from the EC2 Console.
2. Open PowerShell and connect via SSH:
   ```powershell
   ssh -i "C:\path\to\your-key.pem" ubuntu@your-instance-ip
   ```
   ![Image](https://github.com/user-attachments/assets/f106a887-5bd7-471d-8c9e-dea970c94851)
   
4. Accept the SSH key fingerprint (First Time Only): Type `yes` and press Enter.
✅ You are now logged into your EC2 instance! 🎉

### 4.4 Verify Python Installation
Once inside the instance, run:
```bash
python3.9 --version
```
✅ Expected Output: `Python 3.9.5`
![Image](https://github.com/user-attachments/assets/4355147f-e336-469c-9af0-2594d32f6200)


### Understanding Python Versions on Ubuntu  

#### Default Python Version in Ubuntu  
Ubuntu 20.04 comes pre-installed with **Python 3.8.10**. You can verify this by running:  

```sh
python3 --version
```
**Expected Output:**  
```
Python 3.8.10
```

#### Installing Python 3.9  
Since Ubuntu manages multiple Python versions, you need to install Python 3.9 manually:  

```sh
sudo apt-get install -y python3.9
```

Once installed, verify the installation:  

```sh
python3.9 --version
```
**Expected Output:**  
```
Python 3.9.5
```

#### Why `python` Command is Not Available by Default  
By default, Ubuntu only includes `python3`, and **not** `python`. Running:  

```sh
python --version
```
Results in:  
```
Command 'python' not found
```

#### Why Ubuntu Uses `python3` Instead of `python`  

1. **Legacy vs. Modern Versions:**  
   - Older Ubuntu versions had **both** Python 2 and Python 3.  
   - `python` referred to **Python 2**, while `python3` referred to **Python 3**.  
   - Since Python 2 reached **end-of-life (EOL)** on January 1, 2020, Ubuntu 20.04 and later **removed Python 2**.  

2. **Ubuntu’s Design Choice:**  
   - If `python` was included by default, old scripts designed for Python 2 might **break**.  
   - To enforce clarity, Ubuntu **only** includes `python3`.  

Running `python` without installing it will always result in:  
```
Command 'python' not found
```

### 🎉 Conclusion  
You have successfully:  
✅ Set up **Packer**  
✅ Created an **AWS AMI**  
✅ Deployed an **EC2 instance with Python 3.9**  

🚀 Now you can use your instance for Python development on AWS!  
You have successfully set up Packer, created an AWS AMI, and deployed an EC2 instance with Python 3.9! 🚀

---


## Interactive acceptance walkthrough

[Open the live workbench](https://smriti2303.github.io/smriti-portfolio/demos/lab/?project=docker) · [Run the portfolio's live QA checks](https://smriti2303.github.io/smriti-portfolio/qa/index.html)

Configure a simulated container lifecycle, with invalid port values preventing build, start and export actions.

The browser workbench uses synthetic data and simulates the listed workflows; it does not connect to production services or perform real transactions. Run `node --test workbench/test.cjs` to verify the shared local data-processing engine.
