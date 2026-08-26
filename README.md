Absolutely. Since you are going to type it directly into `nano README.md`, paste this **entire content** into Nano.

# Project 9 - Ansible + Docker Deployment

## Project

**Project Title:** Ansible Docker Deployment

**Project Number:** Project 9

**Platform:** Google Cloud Platform

**Virtual Machine:** project9-ansible-docker

**Operating System:** Ubuntu 24.04.4 LTS

**Configuration Management Tool:** Ansible

**Container Platform:** Docker

**Web Server:** Nginx

**Application Port:** 8080

---

# Project Overview

This project demonstrates **automated Docker deployment using Ansible on a Google Cloud Platform virtual machine**.

A Google Cloud Compute Engine VM running Ubuntu 24.04.4 LTS was created for the project.

Ansible was used to automate the complete Docker deployment process.

The Ansible playbook performs the following operations:

- Verifies the target system
- Installs Docker
- Starts the Docker service
- Pulls the Nginx Docker image
- Creates the Project 9 webpage
- Runs an Nginx Docker container
- Maps the container port to port 8080
- Deploys the application automatically
- Allows the application to be accessed through the VM public IP

The project demonstrates how **Ansible can be used to automate container deployment and configuration management**.

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Google Cloud Platform | Cloud infrastructure |
| Google Compute Engine | Virtual machine |
| Ubuntu 24.04.4 LTS | Operating system |
| Ansible 2.16.3 | Configuration management |
| Docker 29.1.3 | Container platform |
| Nginx | Web server |
| Git | Version control |
| GitHub | Source code repository |
| YAML | Ansible playbook |
| HTML | Web application |
| Bash | Command-line administration |

---

## Project Environment

```text
Cloud Platform       : Google Cloud Platform
VM Name              : project9-ansible-docker
Zone                 : asia-south1-b
Operating System     : Ubuntu 24.04.4 LTS
Ansible Version      : 2.16.3
Docker Version       : 29.1.3
Web Server           : Nginx
Application Port     : 8080
Container Port       : 80
External IP          : 34.100.142.212
```

---

# Project Architecture

```text
                         Google Cloud Platform
                                  |
                                  v
                         Compute Engine VM
                                  |
                                  v
                    project9-ansible-docker
                                  |
                                  v
                         Ubuntu 24.04.4
                                  |
                                  v
                              Ansible
                                  |
                    +-------------+-------------+
                    |                           |
                    v                           v
              Install Docker             Configure Docker
                    |                           |
                    +-------------+-------------+
                                  |
                                  v
                         Pull Nginx Image
                                  |
                                  v
                         Create Webpage
                                  |
                                  v
                       Run Docker Container
                                  |
                                  v
                             Nginx
                        Container Port 80
                                  |
                                  v
                         VM Port 8080
                                  |
                                  v
                        Google Cloud Firewall
                                  |
                                  v
                              Browser
                                  |
                                  v
                         34.100.142.212:8080
```

---

## Deployment Workflow

```text
Google Cloud VM
       |
       v
Install Ansible
       |
       v
Create Project Directory
       |
       v
Create Inventory
       |
       v
Create Ansible Playbook
       |
       v
Ansible Ping
       |
       v
Syntax Check
       |
       v
Run Ansible Playbook
       |
       v
Install Docker
       |
       v
Start Docker
       |
       v
Pull Nginx Image
       |
       v
Create Webpage
       |
       v
Run Nginx Container
       |
       v
Expose Port 8080
       |
       v
Browser
       |
       v
Application Output
```

---

# Application Code

The application is a simple HTML webpage served by an Nginx Docker container.

The webpage displays:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Project 9 - Ansible Docker</title>
</head>
<body>

    <h1>Project 9 - Ansible + Docker</h1>

    <h2>Automated Nginx Deployment</h2>

    <p>
        Nginx container successfully deployed using Ansible and Docker.
    </p>

    <p>
        Project 9 - Dheeraj Paramata
    </p>

</body>
</html>
```

The webpage is served by Nginx inside the Docker container.

---

# Project Structure

```text
project9-ansible-docker/
│
├── inventory
├── playbook.yml
├── README.md
│
└── screenshots/
    ├── 01-ansible-ping.png
    ├── 02-syntax-check.png
    ├── 03-playbook-success.png
    ├── 04-docker-container.png
    ├── 05-curl-output.png
    └── 06-browser-output.png
```

---

# Ansible Inventory

The inventory file is:

```text
inventory
```

The project uses the local Google Cloud VM as the Ansible target.

Example:

```ini
[local]
localhost ansible_connection=local
```

The local connection allows Ansible to execute the configuration tasks directly on the VM.

---

# Ansible Playbook

The main automation is performed using:

```text
playbook.yml
```

The playbook performs the following tasks:

```text
Gathering Facts
      |
      v
Install Docker
      |
      v
Start Docker
      |
      v
Pull Nginx Docker Image
      |
      v
Create Project 9 Webpage
      |
      v
Run Nginx Container
```

The playbook successfully completed all tasks.

---

# Requirements

## Cloud Requirements

The following Google Cloud resources are required:

- Google Cloud Platform account
- Google Compute Engine VM
- Ubuntu 24.04.4 LTS
- SSH access
- External IP address
- GCP firewall rule
- TCP port 8080 allowed

---

## Software Requirements

The project requires:

- Ubuntu Linux
- Ansible
- Docker
- Nginx Docker image
- Git
- GitHub account
- Bash terminal

---

## Ansible Requirements

The project uses Ansible modules for:

```text
apt
service
docker_image
copy
docker_container
```

---

# Commands Used

## 1. Check Operating System

```bash
cat /etc/os-release
```

The VM was confirmed to be running:

```text
Ubuntu 24.04.4 LTS
```

---

## 2. Update Packages

```bash
sudo apt update
```

---

## 3. Check Ansible Version

```bash
ansible --version
```

Output:

```text
ansible [core 2.16.3]
```

---

## 4. Check Docker Version

```bash
docker --version
```

Output:

```text
Docker version 29.1.3
```

---

## 5. Test Docker Installation

```bash
sudo docker run --rm hello-world
```

The command successfully displayed:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

This confirmed that Docker was working correctly.

---

## 6. Create Project Directory

```bash
mkdir -p ~/project9-ansible-docker
```

---

## 7. Enter Project Directory

```bash
cd ~/project9-ansible-docker
```

---

## 8. Create Inventory

```bash
nano inventory
```

---

## 9. Create Ansible Playbook

```bash
nano playbook.yml
```

---

## 10. Test Ansible Connectivity

```bash
ansible -i inventory local -m ping
```

Expected result:

```text
localhost | SUCCESS
```

---

## 11. Check Playbook Syntax

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
```

Output:

```text
playbook: playbook.yml
```

This confirms that the playbook syntax is valid.

---

## 12. Run Ansible Playbook

```bash
ansible-playbook -i inventory playbook.yml
```

The playbook automatically:

```text
Installed Docker
Started Docker
Pulled Nginx image
Created webpage
Started Nginx container
```

---

## 13. Check Docker Containers

If Docker requires administrator privileges:

```bash
sudo docker ps
```

This displays the running Nginx container.

---

## 14. Check Docker Images

```bash
sudo docker images
```

The Nginx image should be listed.

---

## 15. Test the Application Locally

```bash
curl http://localhost:8080
```

The HTML webpage should be returned.

---

## 16. Check Docker Container

```bash
sudo docker ps
```

The Nginx container should show a port mapping similar to:

```text
0.0.0.0:8080->80/tcp
```

---

## 17. Check Docker Service

```bash
sudo systemctl status docker --no-pager
```

Expected:

```text
Active: active (running)
```

---

# GCP Firewall Configuration

The application runs on port **8080**.

A Google Cloud firewall rule was created to allow external access to the application.

## Firewall Configuration

```text
Protocol : TCP
Port     : 8080
Source   : 0.0.0.0/0
```

The firewall allows users to access:

```text
http://34.100.142.212:8080
```

---

# Docker Deployment

The Nginx application runs inside a Docker container.

The container uses the Nginx image from Docker Hub.

```text
Nginx Image
     |
     v
Docker Container
     |
     v
Container Port 80
     |
     v
Host Port 8080
     |
     v
Browser
```

The port mapping is:

```text
8080:80
```

This means:

```text
VM Port 8080
      |
      v
Container Port 80
```

---

# Output

## Ansible Ping Output

Ansible successfully connected to the local target.

```text
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

This confirms that Ansible was working correctly.

---

## Syntax Check Output

The playbook syntax check returned:

```text
playbook: playbook.yml
```

This confirms that the YAML playbook syntax was valid.

---

## Ansible Playbook Output

The playbook completed successfully.

The major tasks were:

```text
TASK [Gathering Facts]
ok: [localhost]

TASK [Install Docker]
ok: [localhost]

TASK [Start Docker]
ok: [localhost]

TASK [Pull Nginx Docker image]
changed: [localhost]

TASK [Create Project 9 webpage]
changed: [localhost]

TASK [Run Nginx container]
changed: [localhost]
```

Final recap:

```text
PLAY RECAP

localhost : ok=6
changed=3
unreachable=0
failed=0
skipped=0
rescued=0
ignored=0
```

The important result was:

```text
failed=0
```

This confirms that the Ansible deployment completed successfully.

---

# Docker Output

Docker successfully downloaded the Nginx image and created the container.

The running container was verified using:

```bash
sudo docker ps
```

The container exposed Nginx through:

```text
Host Port: 8080
Container Port: 80
```

---

# Curl Output

The application was tested locally using:

```bash
curl http://localhost:8080
```

The response contained:

```text
Project 9 - Ansible + Docker

Automated Nginx Deployment

Nginx container successfully deployed using Ansible and Docker.

Project 9 - Dheeraj Paramata
```

This confirms that the Nginx container was serving the webpage correctly.

---

# Browser Output

The application was accessed through the Google Cloud public IP:

```text
http://34.100.142.212:8080
```

The browser successfully displayed:

```text
Project 9 - Ansible + Docker

Automated Nginx Deployment

Nginx container successfully deployed using Ansible and Docker.

Project 9 - Dheeraj Paramata
```

This confirms successful external access to the Dockerized Nginx application.

---

# Result

Project 9 was successfully completed.

Ansible was used to automate Docker and Nginx deployment on a Google Cloud VM.

The complete deployment process was:

```text
Google Cloud VM
       |
       v
Ansible
       |
       v
Docker Installation
       |
       v
Docker Service
       |
       v
Nginx Image
       |
       v
Docker Container
       |
       v
Nginx Web Server
       |
       v
Port 8080
       |
       v
Browser
```

## Final Verification

| Component | Result |
|---|---|
| Google Cloud VM | SUCCESS |
| Ubuntu 24.04.4 | SUCCESS |
| Ansible 2.16.3 | SUCCESS |
| Docker 29.1.3 | SUCCESS |
| Docker Hello World | SUCCESS |
| Ansible Ping | SUCCESS |
| Playbook Syntax | SUCCESS |
| Playbook Execution | SUCCESS |
| Docker Installation | SUCCESS |
| Docker Service | RUNNING |
| Nginx Image | SUCCESS |
| Docker Container | RUNNING |
| Port 8080 | ACCESSIBLE |
| Local curl Test | SUCCESS |
| Browser Test | SUCCESS |

---

# Application URL

The deployed application was accessed at:

```text
http://34.100.142.212:8080
```

---

# Screenshots

## 1. Ansible Ping

Shows successful Ansible connectivity.

![Ansible Ping](screenshots/01-ansible-ping.png)

---

## 2. Ansible Syntax Check

Shows successful playbook syntax validation.

![Syntax Check](screenshots/02-syntax-check.png)

---

## 3. Ansible Playbook Success

Shows successful execution of the complete Ansible playbook.

![Playbook Success](screenshots/03-playbook-success.png)

---

## 4. Docker Container

Shows the Nginx Docker container running successfully.

![Docker Container](screenshots/04-docker-container.png)

---

## 5. Curl Output

Shows the Project 9 webpage returned from the Nginx container.

![Curl Output](screenshots/05-curl-output.png)

---

## 6. Browser Output

Shows the application successfully accessed through the Google Cloud public IP and port 8080.

![Browser Output](screenshots/06-browser-output.png)

---

# Troubleshooting

## Docker Permission Denied

If the following error occurs:

```text
permission denied while trying to connect to the Docker API
```

use:

```bash
sudo docker ps
```

Docker access can also be configured for the current user by adding the user to the Docker group:

```bash
sudo usermod -aG docker $USER
```

Then log out and log back in.

---

## Docker Service Not Running

Check:

```bash
sudo systemctl status docker
```

Start Docker if required:

```bash
sudo systemctl start docker
```

Enable Docker at startup:

```bash
sudo systemctl enable docker
```

---

## Browser Timeout

If the application cannot be accessed through the browser, verify the Google Cloud firewall rule.

Required:

```text
Protocol : TCP
Port     : 8080
```

Then verify that the Docker container is running:

```bash
sudo docker ps
```

---

## Container Not Running

Check:

```bash
sudo docker ps -a
```

View container logs:

```bash
sudo docker logs <container-name>
```

---

## Check Application Locally

Test the application directly on the VM:

```bash
curl http://localhost:8080
```

If the webpage appears, the Docker deployment is working and the issue is likely related to firewall/network access.

---

# Conclusion

This project demonstrates how **Ansible can automate Docker-based application deployment on Google Cloud Platform**.

Instead of manually installing Docker, configuring the Docker service, downloading the Nginx image, creating the webpage, and starting the container, these operations were automated through an Ansible playbook.

The project successfully demonstrated:

```text
Ansible
   |
   v
Docker
   |
   v
Nginx Container
   |
   v
Web Application
   |
   v
Google Cloud VM
   |
   v
Browser
```

The Nginx application was successfully deployed inside a Docker container and made accessible through port **8080**.

The project provided practical experience with:

- Google Cloud Platform
- Compute Engine
- Ubuntu Linux
- Ansible
- Configuration Management
- Docker
- Docker Containers
- Nginx
- YAML
- Bash
- Git
- GitHub
- Firewall Configuration
- Containerized Web Application Deployment

This project demonstrates the DevOps principle of **automating infrastructure and application deployment using configuration management and containers**.

---

# Author

**Dheeraj Paramata**

**B.Tech - Computer Science & Engineering (AIML)**

**Project 9 - Ansible + Docker Deployment**

---
