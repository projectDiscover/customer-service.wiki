Welcome to the customer-service wiki! Please read this page for detailed information about the project setup, application component, build and deployment process etc.

## Step 1: Build an API
The API has been build using Springboot and H2 DB. The code base contains required configurations for DB schema creation, connection parameters etc. Refer the [Wiki section](https://github.com/projectDiscover/customer-service/wiki/DB-Schema) for DB schema details.

## Step 2: Integration and/or Acceptance Testing

## Step 4: Containerization
Follow the below steps to containerize and run the app

* Build the image using - $ ./gradlew bootBuildImage --imageName=payments/customer-service-app:latest

* Verify the image- $ docker images payments/customer-service-app

* Run the Image- $ docker run -p 8080:8080 --name customer-service-app -t payments/customer-service-app

* Stop the container: $ docker stop customer-service-app

