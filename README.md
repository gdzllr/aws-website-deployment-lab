# aws-website-deployment-lab
This project demonstrates how to deploy and troubleshoot a web server hosted on an AWS EC2 instance.
## Architecture
User Browser → Internet → AWS EC2 Instance → Apache Web Server → Static Website

## Technologies Used
- AWS EC2
- Amazon Linux
- Apache HTTP Server
- Linux Command Line
- Networking (Security Groups / Ports)

## Setup Steps

### 1. Launch EC2 Instance
- Created an EC2 instance using Amazon Linux
- Configured security group rules:
  - Port 22 (SSH)
  - Port 80 (HTTP)

### 2. Install Apache
SSH into the instance and run:

```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

### 3. Create Website Page

Navigate to the web directory:

```bash
cd /var/www/html
sudo nano index.html
```

Example HTML:

```html
<h1>AWS Web Server Test</h1>
<p>This site is hosted on an EC2 instance.</p>
```

### 4. Test Website
Open a browser and visit:

```
http://<EC2-public-IP>
```

## Troubleshooting Scenarios

### Issue: Website Not Loading
Possible causes:
- Apache service stopped
- Port 80 blocked in security group

Solution:
```
sudo systemctl start httpd
```

Check security group settings in AWS.

### Issue: Cannot SSH into Instance
Possible causes:
- Port 22 blocked
- incorrect key permissions

Fix key permissions:

```
chmod 400 keypair.pem
```

## Lessons Learned
- How web servers are deployed in cloud environments
- How networking rules affect server accessibility
- Troubleshooting service availability issues
- Importance of documenting technical solutions
