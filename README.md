# Java Web Application - Jenkins CI/CD on AWS EC2

A small generic Spring Boot web application used to demonstrate a Jenkins CI/CD workflow:
GitHub source control -> Jenkins checkout -> Maven build and tests -> deploy JAR to an AWS EC2 application server.

## Project contents
- `src/main/java`: Spring Boot application and REST endpoints
- `src/main/resources/static/index.html`: browser homepage
- `src/test/java`: automated API tests
- `pom.xml`: Maven build configuration
- `Jenkinsfile`: CI/CD pipeline
- `deployment/javawebapp.service`: Linux systemd service

## Prerequisites
- Two Ubuntu EC2 instances are recommended: one for Jenkins and one for the application.
- Java 21 and Maven on the Jenkins machine (or configured as Jenkins tools).
- Java 21 on the application EC2 instance.
- GitHub repository containing this project.
- Jenkins plugins: Pipeline, Git, SSH Agent.

## 1. Run locally (optional)
Install JDK 21 and Maven, then run:
```bash
mvn clean verify
mvn spring-boot:run
```
Open `http://localhost:8080`. Test:
```bash
curl http://localhost:8080/api/hello
curl http://localhost:8080/api/health
```

## 2. Prepare the application EC2 instance
Connect to the application instance:
```bash
ssh -i your-key.pem ubuntu@APP_SERVER_PUBLIC_IP
sudo apt update
sudo apt install -y openjdk-21-jre
mkdir -p /home/ubuntu/javawebapp
```
Copy `deployment/javawebapp.service` to `/etc/systemd/system/javawebapp.service`:
```bash
sudo cp javawebapp.service /etc/systemd/system/javawebapp.service
sudo systemctl daemon-reload
```
Allow the ubuntu user to restart and check this one service without a password:
```bash
echo 'ubuntu ALL=(root) NOPASSWD: /usr/bin/systemctl restart javawebapp, /usr/bin/systemctl is-active javawebapp' | sudo tee /etc/sudoers.d/javawebapp
sudo chmod 440 /etc/sudoers.d/javawebapp
sudo visudo -cf /etc/sudoers.d/javawebapp
```
The JAR is deployed by Jenkins to `/home/ubuntu/javawebapp/app.jar`.

## 3. AWS security groups
For the Jenkins EC2 instance:
- TCP 22: only your public IP
- TCP 8080 (Jenkins UI): only your public IP

For the application EC2 instance:
- TCP 22: Jenkins EC2 security group (and your IP temporarily if needed for setup)
- TCP 8080: your public IP for browser testing; preferably restrict further in a real environment

Do not leave SSH open to `0.0.0.0/0`. Use your actual EC2 public IP addresses in the configuration.

## 4. Configure Jenkins
Install Jenkins on an Ubuntu EC2 instance using the current official Jenkins installation instructions. Ensure the machine has Java 21 and Maven available. In Jenkins:
1. Manage Jenkins -> Tools.
2. Add JDK installation named `JDK21` (configure the JDK 21 home, or use an approved automatic installer).
3. Add Maven installation named `Maven3`.
4. Install Pipeline, Git and SSH Agent plugins.
5. Create a Pipeline job and select "Pipeline script from SCM" -> Git.
6. Enter the GitHub repository URL and branch (for example `main`).

If the repository is private, add a GitHub credential for checkout. For a public repository, no GitHub credential is normally required.

## 5. Add deployment SSH credential to Jenkins
On the Jenkins controller/agent that runs the pipeline, use an SSH key that is authorized on the application EC2 instance. In Jenkins -> Credentials -> System -> Global credentials -> Add Credentials:
- Kind: SSH Username with private key
- Username: `ubuntu`
- Private key: paste the private key corresponding to the public key in `/home/ubuntu/.ssh/authorized_keys` on the app server
- ID: `ec2-deploy-key`

Never commit the private key into GitHub. Verify the app server host key before trusting it. `ssh-keyscan` in this lab pipeline is convenient but does not authenticate the server by itself; production setups should pin a verified host key.

## 6. Update Jenkinsfile
Replace `YOUR_APP_SERVER_PUBLIC_IP` with the application EC2 public IP address. Commit and push the change to GitHub.

## 7. Run the pipeline
In Jenkins, open the Pipeline job and click Build Now. Expected stages:
1. Checkout
2. Build and Test
3. Deploy to Cloud Server

The Maven `verify` phase compiles, runs tests and packages `target/java-web-app.jar`. Jenkins copies this JAR to the application server and restarts the systemd service.

## 8. Verify deployment
Open:
- `http://APP_SERVER_PUBLIC_IP:8080/` - homepage
- `http://APP_SERVER_PUBLIC_IP:8080/api/hello` - JSON response
- `http://APP_SERVER_PUBLIC_IP:8080/api/health` - expected `{"status":"UP"}`

On the application EC2 instance:
```bash
sudo systemctl status javawebapp
sudo journalctl -u javawebapp -n 50 --no-pager
```
In Jenkins, confirm the final pipeline status is SUCCESS and inspect Console Output.

## 9. GitHub-triggered builds (optional)
For automatic builds on every push, configure a GitHub webhook pointing to your Jenkins endpoint and enable the GitHub hook trigger in the Jenkins job. For a lab, polling or manually clicking Build Now is also acceptable. Secure Jenkins before exposing webhook endpoints publicly.

## Troubleshooting
- **Maven/JDK tool not found:** confirm Jenkins Tools names exactly match `JDK21` and `Maven3`; confirm the Jenkins execution node has Java 21.
- **SSH permission denied:** check Jenkins credential ID, username `ubuntu`, matching public key in `authorized_keys`, and app-server security group.
- **Connection timed out:** check EC2 public IP and security-group inbound rules.
- **Service fails:** run `sudo journalctl -u javawebapp -n 100 --no-pager`; verify Java 21 is installed and JAR exists.
- **Port 8080 not reachable:** confirm service is active and app-server security group allows TCP 8080 from your IP.

## Lab cleanup / cost
When finished, stop or terminate lab EC2 instances according to your lab instructions. In AWS Academy Learner Lab, follow the lab's own lifecycle rules. Stopping an EC2 instance may not remove every chargeable resource (for example, some storage can remain); terminate resources only when you no longer need them and are allowed to do so.
