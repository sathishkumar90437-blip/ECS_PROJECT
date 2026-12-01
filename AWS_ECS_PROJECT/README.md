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
  First you need java 17 and maven to run this project  
  then,
  java -version
mvn -version
git --version
mvn clean package
java -jar target/*.jar

--After that you can access this project using port 8080.
