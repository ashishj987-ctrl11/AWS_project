# AWS_project

<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/cd448768-88a9-42bb-b512-5e0fc4cb6254" />
<img width="1892" height="972" alt="image" src="https://github.com/user-attachments/assets/82e04c93-e25a-4e4f-b96e-a2f86f1c73b9" />
<img width="1881" height="1000" alt="image" src="https://github.com/user-attachments/assets/01d7464d-1358-43aa-996d-bf086bdb93b5" />



# Static Web Application Deployment on AWS EC2 using Apache (HTTPD)

A cloud-hosted responsive web application deployed on an **Amazon EC2** instance running **Amazon Linux 2023**, configured with **Apache HTTP Server (`httpd`)**, and integrated with **GitHub** for version control and continuous content updates.

---

## Architecture Overview

1. **Source Control (GitHub):** Web application files (`HTML5`, `CSS3`, `JavaScript`, and assets) are hosted and managed in a GitHub repository.
2. **Cloud Compute (AWS EC2):** Provisioned an Amazon Linux 2023 (`t3.micro`) virtual server in AWS (`us-east-1`).
3. **Network & Security (Security Groups):** Configured inbound firewall rules to allow **SSH (Port 22)** for secure administration and **HTTP (Port 80)** for public web traffic.
4. **Web Server (Apache `httpd`):** Installed and enabled `httpd` to serve static web files from `/var/www/html/`.

---

## Key AWS & Linux Concepts Demonstrated

* **EC2 Instance Provisioning:** Selecting an Amazon Machine Image (AMI), choosing a Free Tier eligible instance type (`t3.micro`), and assigning a public IPv4 address.
* **Key-Pair Authentication & SSH:** Connecting securely from Windows to a remote Linux server using a `.pem` private key via **MobaXterm**.
* **Security Groups:** Managing stateful virtual firewalls on AWS to control inbound traffic over Port 22 (SSH) and Port 80 (HTTP).
* **Linux Package & Service Management:** Using `dnf` to install `git` and `httpd`, and `systemctl` to start and enable background web services on system boot.
* **Git-Based Deployment Workflow:** Cloning a repository onto an EC2 instance, deploying updates to `/var/www/html/`, and pulling live changes from GitHub (`git pull`).

---

## Step-by-Step Deployment Commands

```bash
# 1. Switch to root user
sudo su -

# 2. Update packages and install Git & Apache (HTTPD)
dnf update -y
dnf install git httpd -y

# 3. Clone the web application repository
git clone https://github.com/ashishj987-ctrl11/AWSDemo.git

# 4. Deploy website files to the Apache web root directory
\cp -rf AWSDemo/* /var/www/html/

# 5. Start and enable the Apache web server
systemctl start httpd
systemctl enable httpd
