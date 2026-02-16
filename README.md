# PROXY SERVER SETUP FOR PYTHON APP DEPLOYMENT
### Project Description 
This project involves setting up a proxy server using Nginx to forward requests to a Python application. The Python app is deployed and running, and Nginx is used as a reverse proxy to handle incoming traffic and forward it to the appropriate backend service. 
## Architecture 

![alt text](image.jpeg)
In this system Nginx serves as an intermediary between the client and the Python web application.
- **Client**: Sends HTTP requests to the Nginx server.
- **Nginx (Proxy Server)**: Nginx receives the requests and forwards them to the Python app running on a specific port (localhost:5000).
- **Python Application**: The backend processes the request and sends the response back to Nginx.
- **Nginx (Reverse Proxy)**: Nginx receives the response from the Python app and forwards it to the client.
## Setup Steps
### Step 1: Launch EC2 Instance
1. Created EC2 instance
Opened ports:
22 → SSH
80 → HTTP
5000 → Python App

![alt text](1instance.jpeg)
2. Connected to Instance
3. Installed Python & Clone App
```
sudo yum install python3 python3-pip git -y
git clone https://github.com/iamtruptimane/pythonapp.git
cd pythonapp
```
![alt text](2pythoninstall.jpeg)
### Step 2. Install Python Dependencies 
Python app has all necessary dependencies installed. Created a virtual environment and installed the dependencies using:
```
# Create a virtual environment and activate it
sudo python3 -m venv myenv
sudo bash myenv/bin/activate

# Install dependencies
sudo pip install -r requirements.txt
```

![alt text](3requirements.jpeg)
### Step 3. Start the Python App
Run Python application :
```
sudo python3 app.py 
```
App is listening on port - localhost:5000.
### Step 4 . Install Nginx 
Installed Nginx .
```
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```
![alt text](<nginx install.jpeg>)
### Step 5. Configure Nginx for Reverse Proxy
1. Edited the Nginx configuration file:
```
cd /etc/nginx/
sudo vim nginx.conf
```
![alt text](nginx.conf.jpeg)

2. Added the proxy settings for the Python app. 
Add
```
location / {
proxy_pass http://localhost:5000;
}
```
![alt text](proxy-pass.jpeg)

3. Save and exit the configuration file.
### Step 6. Restart Nginx
After configuring Nginx, restarted the service to apply the changes:
```
sudo systemctl restart nginx
```
### Step 7. Run Python Application
Run/start the Python App .
```
cd /home/ec-user/pythonapp/
sudo python3 app.py
```
### Step 8. Test the Setup
On browser ,navigate to
```
 http://<EC2-Public-IP>
 ```
 ![alt text](4deployed.jpeg)

Outcome: Python app being served via Nginx.
## Outcome 
- **Security**: The application's internal port is hidden from the public internet.
- **Efficiency**: Nginx handles many simultaneous connections more efficiently than standard Python servers.
- **Scalability**: Ready to implement Load Balancing if multiple app instances are needed later.
## Conclusion 
The integration of Nginx as a reverse proxy for the Python application provides an efficient and scalable setup for handling incoming web traffic.
This project provides a robust, production-ready deployment for a Python application and is easily extendable for future needs.