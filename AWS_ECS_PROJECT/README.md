# springboot-aws-deploy

This is a sample microservice to deploy it on AWS ECS.

Health Check command for AWS Task definition : 
```
CMD-SHELL,curl -f http://localhost:8080/actuator/health || exit 1
```


Prerequisite :
1. AWS acconunt.
2. Git and docker installed on the machine.
3. Docker should be started before building docker image.
4. And your favourite code editor 

**Commands to Run this project**
  First you need to install java 17 and maven to run this project  
  then,
1. cd AWS_ECS_PROJECT
2. mvn -version,
3. git --version,
4. chmod +x mvnw,
5. mvn clean package,
6. java -jar target/*.jar

--After that you can access this project using port 8080.

Here is the four commands to restart the jenkins.

1. sudo systemctl daemon-reload
2. sudo systemctl reset-failed jenkins
3. sudo systemctl restart jenkins
4. sudo systemctl enable jenkins
5. sudo systemctl status jenkins

**To switch between java versions.**

1. sudo update-alternatives --config java

**Instead of switching between versions ->
Permanently configure Jenkins to use Java 21**

Create the configuration directory
sudo mkdir -p /etc/systemd/system/jenkins.service.d


Step 2: Open the override file
sudo nano /etc/systemd/system/jenkins.service.d/override.conf


Paste the following code (preserve any existing unrelated settings):
[Service]
Environment="JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64"
Environment="JENKINS_JAVA_CMD=/usr/lib/jvm/java-21-openjdk-amd64/bin/java"

**Then, Reload and restart with the above 4 commands**




