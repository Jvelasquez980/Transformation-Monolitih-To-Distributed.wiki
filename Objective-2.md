# Deployment of the monolitith app scalade

- We select the horizontal patter to scalate the app, so we have made an autoscalling group to decrease the impact that only one instance can have, and also we separate the database from each instance to have all the information share between all the diferent new instances that the ASG will generate.

## Insfrastructure of the EC2 Base

- Cloud Provider: AWS
- Instances (1): EC2
- - AMI: Ubuntu Server 22.04 LTS
- - Type: t2.micro
- - Available ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)
- Domain: www.proyecto2telematica.online (GoDaddy) It was a subdomain
- Technologies: 
- - Docker
- - Docker Compose
- - Flask
- - NGINX
- - Certbot (SSL)

## Steps mades
### 1. Creation of the VM
- - An instance was created on EC2 with Ubuntu Server
- - The security rules have been set up to enable the http/https traffic
- - The key pairs have been create
### 2. Dependencies Installation
```bash
sudo apt update
sudo apt install -y docker.io docker-compose nginx certbot python3-certbot-nginx
sudo systemctl enable docker
sudo usermod -aG docker $USER
```
### 3. Deployment
```bash
git clone https://github.com/<usuario>/bookstore-monolitica.git
cd Transformation-Monolitih-To-Distributed
docker-compose up -d
```
- From app.py we have changed the SQLACHEMY_DATABASE_URI
```python
app = Flask(__name__)
app.config['SECRET_KEY'] = 'secretkey'
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://user:password@ip:3306/bookstore' # <--------
```
- From config.py we have changed the same
- And from the docker compose we deleted, the mysql service, because we use another intance EC2, and there will be our data base
- This project with the changes could be found in the Scalde branch from our git repository
### 4. Domain Configuration
- We made a subdomain from the domain that we had form goDaddy

### 5. NGINX Configuration
```bash
sudo nano /etc/nginx/sites-available/bookstore
```
```nginx
server {
    server_name www.proyecto2telematica.online;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/proyecto2telematica.online/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/proyecto2telematica.online/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot


}
server {
    listen 80;
    server_name www.proyecto2telematica.online;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

```
- Activation
```bash
sudo ln -s /etc/nginx/sites-available/bookstore /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```
### 6. Certification SSL with 
```bash
sudo certbot --nginx -d www.proyecto2telematica.online
```

## Insfrastructure of the EC2 data base

- Cloud Provider: AWS
- Instances (1): EC2
- - AMI: Ubuntu Server 22.04 LTS
- - Type: t2.micro
- - Available ports: 3306 SQL
- 18.235.143.239
- Technologies: 
- - MySql
## Steps made
### 1. Creation of the VM
- - An instance was created on EC2 with Ubuntu Server
- - The security rules have been set up to enable the MySql traffic or port 3306
- - The key pairs have been create
### 2. Dependencies Installation
```bash
sudo apt update
sudo apt install -y mysql-server
```
### 3. We allowed the remote connections
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```
- Over the line that says "bind-address" we put ip 0.0.0.0 to allow any conections
```bash
sudo systemctl restart mysql
```
### 4. Creation of the data base and user to gain access to the database
```bash
sudo mysql
```
```MySql
CREATE DATABASE bookstore;
CREATE USER 'admin'@'%' IDENTIFIED BY 'TuClaveSegura';
GRANT ALL PRIVILEGES ON bookstore.* TO 'admin'@'%';
FLUSH PRIVILEGES;
EXIT;
```
- And we change the auth method to the database
```MySql
ALTER USER 'user'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
FLUSH PRIVILEGES;
```

### We succesfully configure our share database
## AMI From the base instance
- We made the image that will be use by the ASG to launch new instances
## Launch Templates
- We basically select the same values from the base instance
## Load Balancer
- This load balancer allows http and https traffic in their SG.
- Also we made the target grops for each protocol.
## Auto Scaling Group
Use the Launch Template with the custom AMI

- Capacity: 80% CPU usage

- Minimum: 1 instance

- Desired: 1

- Maximum: 3

- Configured to distribute instances across multiple Availability Zones

- Monitors instance health and automatically replaces failed instances
- Is connect with the Load Balancer and is capable of distributed the incoming traffic between all the instances

## 7. Architecture

![image](https://github.com/user-attachments/assets/e4961334-069e-4762-a050-e0d2caf62731)

