Welcome to the customer-service wiki! Please read this page for detailed information about the project setup, application component, build and deployment process etc.





## Step 4: Containerization
Follow the below steps to containerize and run the app

* Build the image using - $ ./gradlew bootBuildImage --imageName=payments/customer-service-app:latest

* Verify the image- $ docker images payments/customer-service-app

* Run the Image- $ docker run -p 8080:8080 --name customer-service-app -t payments/customer-service-app

* Stop the container: $ docker stop customer-service-app

