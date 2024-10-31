Welcome to the customer-service wiki! Please read this page for detailed information about the project setup, application component, build and deployment process etc.

## Step 1: Build an API
The API has been build using Springboot and H2 DB. The code base contains required configurations for DB schema creation, connection parameters etc. Refer the [Wiki section](https://github.com/projectDiscover/customer-service/wiki/DB-Schema) for DB schema details.

## Step 2: Integration and/or Acceptance Testing
The integration testing can be done using BDD technologies like Cucumber, Gherkins etc. Where feature files will be written for various test cases. The BDDs will be executed from the pipeline using the shell script.

## Step 3: Provide Instrumentation of your API (Observability)
There are healthcheck, readiness, liveness actuator endponts configured to provide observability matrix. Along with that, there will be DataDog agent configured, that will monitor the service, dependent services, DB and any other service components and generate the dashboard with SLO, SLI and error budget. The log will be send as JSON log to Kibana and will be available in Kibana via Central logging system. 

![image](https://github.com/user-attachments/assets/1a70cd58-a904-4fba-8bb6-c422fc4c9242)


## Step 4 & 5: Containerization
Follow the below steps to containerize and run the app

* Build the image using - $ ./gradlew bootBuildImage --imageName=payments/customer-service-app:latest

* Verify the image- $ docker images payments/customer-service-app

* Run the Image- $ docker run -p 8080:8080 --name customer-service-app -t payments/customer-service-app

* Stop the container: $ docker stop customer-service-app


## Step 6: CI/CD
* The developer pushed the code in Git
* The Git webhooks triggers Jenkin pipeline
* The Jenkins runs the Build, Junit, Integration Testing, Performance Testing, Static security analysis tool
* Once all the steps are successful, it generates release fitness reports
* Then push the artifact in JFrog Artifactory
* Helm downloads the app artifact and helm chart from enterprise chat repository.
* It interacts with Kube API servers and execute the charts
* The App gets deployed in Pods.

![image](https://github.com/user-attachments/assets/869a4713-4a13-4333-9b95-3dd27693032a)

## Step 7: App Integration
The consumer module is available in repo [here](https://github.com/projectDiscover/customer-service/tree/main/customer-service-consumer).