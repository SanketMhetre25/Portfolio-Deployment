# Project Introduction
This portfolio project showcases my skills, projects, and learning journey. I have used Amazon EC2 to launch a
server and configured Apache/Nginx to host my website. Through this project, I gained hands-on experience
in server setup, deployment, and basic web hosting.
Thank you for visiting my portfolio!

# Architecture Diagram
![alt text](my-portfolo.png)

# Project Steps

## Step 1: Launch EC2 Instance
Logged into AWS Management Console Launched an EC2 instance using Amazon Linux Selected instance type
![alt text](<ec2 lounch.png>)

## step 2: connecting to ec2-server
Used SSH to connect to the instance: ssh -i practice-key.pem" ec2-user@ec2-100-54-201-246.computer-1.
amazonaws
![alt text](<ec2 connect.png>)

## Step 3: Install Web Server
Updated system packages: sudo yum update -y Installed Apache (httpd): sudo yum install httpd -y
![alt text](ec2-updatde.png)

## Step 4: Start Web Server
Started And Enabled Apache service: sudo systemctl start httpd sudo systemctl enable httpd
![alt text](httpd-status.png)

## Step 5: Deploy Portfolio Files
Navigated to web directory: cd /var/www/html Create the directory Portfolio Or created pro.html file and add
one more file ss.jpeg
![alt text](html-ss.png)

## step 6: Change the Path,file and port no
change path: cd /etc/httpd/conf/portfolio. change file: remove the index.html and add pro.html change port
no: 80 remove and add 81
![alt text](httpd.conf.png)

## step 7: sequrity groups in allow the port 81
![alt text](<sequrity group.png>)

## Step 8: Access Website
Opened browser and incognito window: http://your-public-ip http://100.54.201.246:81/ Successfully viewed
deployed portfolio
![alt text](access.png)

## Project Summary
I built and deployed a personal portfolio website using HTML and CSS, hosted on an Amazon EC2 instance
with an Apache web server. This project helped me gain hands-on experience in cloud computing, Linux
server management, and web deployment, showcasing my DevOps skills.
