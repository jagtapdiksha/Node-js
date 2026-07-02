# Node.js Application deployment on Amazon linux (EC2)

## Introduction
This is my node.js first project where i deployed a Node.js Application on an Amazon linux(EC2) server. In this project, i learned how Node.js works as its own server, so no external web server like NGINX or Apache is required. The application files (app.js and package.json) were provided by my mentor through a Github URL and i deployed the project by cloning and running it on the server.

## Architecture

![Architecture](images/node_architecture.jpeg)

## Technologies used
1. Amazon linux (EC2)
2. Git
3. Node.js
4. npm
5. pm2

## Features
* Application directly runs on Node.js
* No need for NGINX or Apache 
* Simple and beginner-friendly architecture
* Accessible via EC2 public IP and port

## Setup & Deployment Steps
### 1. Launch EC2 instance
* Create Amazon linux EC2 instance
![](images/Screenshot1.png)
* Start EC2 instance
![](images/SS-1.png)
* Connect using SSH
![](images/SS-2.png)
* Change hostname as node
![](images/SS-3.png)

### 2. Install Git

sudo yum update <br>
sudo yum install git -y
![](images/SS-4.png)

### 3. Clone Project from Github
git clone
![](images/SS-5.png)

### 4. Go inside Project folder
![](images/SS-6.png)

### 5. Install Dependencies
1. Install node.js
![](images/SS-7.png)
2. Install npm
![](images/Ss-8.png)

### 6. Run Application
node app.js
![](images/SS-9.png)

### 7. Access Application
1. open browser
2. Enter-> your EC2-public_ip:port(3000)
3. Application will be live
![](images/SS-10.png)

## What I Learned
* Installation and configuration Node.js and npm to run backend applications
* Used Git to clone and manage project code
* Learned the structure of a Node.js project:
app.js (server logic)
package.json (dependencies)
* Configured AWS Security Groups to allow traffic on specific ports (e.g., 3000)
* Understood how client-server communication works over HTTP
* Learned to manage applications using PM2
* Running apps in background
* Gained basic troubleshooting skills during deployment

## Future Improvements
* Use Nginx as a reverse proxy and enable HTTPS for better security
* Configure a custom domain using Amazon Route 53
* Implement CI/CD using GitHub Actions or Jenkins
* Use PM2 cluster mode and add a Load Balancer for scalability

## Summary
This project helped me understand how a Node.js application was deployed on an AWS EC2 (Amazon Linux) instance. The code was cloned using Git, dependencies were installed using npm, and the app was run using Node.js. PM2 was used to run the application in the background. The app is accessible through port 3000 using a web browser.
