<img width="940" height="715" alt="image" src="https://github.com/user-attachments/assets/d215f9f6-269d-425b-b08d-5813e5d8e553" />


# Project 2: Automated CI/CD Deployment Pipeline on AWS EC2

An automated continuous deployment pipeline built on **Amazon Linux 2023** using a custom **Bash script (`deploy.sh`)** and **Linux Cron (`cronie`)** to automatically synchronize GitHub commits with a live **Apache (`httpd`)** web server.

---

## How It Works

1. **Code Commit:** Changes are committed to `index.html` on GitHub.
2. **Scheduled Automation (`crond`):** A Linux cron job executes `/root/deploy.sh` every minute.
3. **Automated Sync:** The Bash script pulls the latest changes from GitHub (`git pull origin master`), overwrites `/var/www/html/`, and logs each deployment with a timestamp to `/var/log/deploy.log`.

---

## Key Linux & DevOps Concepts Demonstrated

* **Bash Scripting (`#!/bin/bash`):** Writing executable shell scripts (`chmod +x`) to automate repetitive deployment tasks.
* **Linux Cron Scheduling (`crontab`):** Configuring scheduled background tasks (`* * * * *`) via the `cronie` daemon.
* **Deployment Logging:** Redirecting standard output with timestamps (`date`) into `/var/log/deploy.log` for auditing and troubleshooting.

---

## Implementation Commands

```bash
# 1. Install and enable the cron daemon on Amazon Linux 2023
dnf install cronie -y
systemctl start crond
systemctl enable crond

# 2. Create the deployment script
cat << 'EOF' > /root/deploy.sh
#!/bin/bash
cd /root/AWSDemo
git pull origin master
\cp -rf /root/AWSDemo/* /var/www/html/
echo "Deployed at \$(date)" >> /var/log/deploy.log
EOF

# 3. Make the script executable
chmod +x /root/deploy.sh

# 4. Schedule the cron job to run every minute
(crontab -l 2>/dev/null; echo "* * * * * /root/deploy.sh") | crontab -

