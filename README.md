# -NGINX-Configuration-and-AWS-Deployment-Guide


# NGINX Configuration and AWS Deployment Guide

## 1. ✅ Create a Free AWS Account
- Go to https://aws.amazon.com/ and create a free-tier account.

## 2. ✅ Launch an EC2 Instance and SSH into It

### a. Launch EC2 Instance:
- Choose Ubuntu (e.g., Ubuntu 22.04 LTS).
- Instance type: `t2.micro` (Free Tier).
- Configure key pair for SSH access.

### b. Configure Security Group (Firewall):
Add Inbound Rules:

| Type          | Protocol | Port Range | Source       |
|---------------|----------|------------|--------------|
| SSH           | TCP      | 22         | 0.0.0.0/0 (or your IP) |
| HTTP          | TCP      | 80         | 0.0.0.0/0 |
| HTTPS         | TCP      | 443        | 0.0.0.0/0 |
| Custom TCP    | TCP      | <your-app-port> | 0.0.0.0/0 |

⚠️ Replace `0.0.0.0/0` with your IP for better security if needed.

## 3. ✅ Connect to EC2 via SSH

```bash
ssh -i /path/to/your-key.pem ubuntu@your-ec2-public-ip
4. ✅ Install Node.js and NPM
bash
Copy
Edit
sudo apt update
sudo apt install curl -y
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v
5. ✅ Clone Your GitHub Repository
bash
Copy
Edit
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
6. ✅ Install Dependencies and Run App with PM2
bash
Copy
Edit
npm install
sudo npm install -g pm2
pm2 start index.js --name my-app
pm2 save
pm2 startup
7. ✅ Install and Configure NGINX
bash
Copy
Edit
sudo apt install nginx -y
a. Create a Site Config File:
bash
Copy
Edit
sudo nano /etc/nginx/sites-available/my-app
Paste the following config (adjust your domain and port):

nginx
Copy
Edit
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://localhost:8001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
b. Enable the Configuration:
bash
Copy
Edit
sudo ln -s /etc/nginx/sites-available/my-app /etc/nginx/sites-enabled
c. Test and Reload NGINX:
bash
Copy
Edit
sudo nginx -t
sudo systemctl reload nginx
8. ✅ Setup Firewall (UFW)
bash
Copy
Edit
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status
9. 🔒 Secure Site with SSL (Let’s Encrypt)
bash
Copy
Edit
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
🔁 Test the renewal process:

bash
Copy
Edit
sudo certbot renew --dry-run
💡 Tips:
PM2 logs: pm2 logs

Restart app: pm2 restart my-app

Check app status: pm2 list

Get public IP of EC2: curl ifconfig.me
