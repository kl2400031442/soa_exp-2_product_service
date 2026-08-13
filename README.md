# Product Service - SOA Experiment 2

A simple Product Service developed using Java and Spring Boot as part of the Service-Oriented Architecture (SOA) laboratory.

## Objective

To develop and expose a basic Product Service using a REST API and verify the service using Postman.

## Technologies Used

- Java
- Spring Boot
- Maven
- REST API
- Postman

## Features

- Product Service implementation
- REST API endpoint
- HTTP GET request
- Simple service response
- API testing using Postman

## API Endpoint

### Get Products

**Method:** GET

**URL:**

http://localhost:8080/products

**Response:**

Product Service is running

## Testing

The Product Service was successfully tested using Postman.

**Request:**

GET http://localhost:8080/products

**Status:**

200 OK

**Response:**

Product Service is running

## Project Structure

src/
└── main/
    ├── java/
    │   └── com/
    │       └── klu/
    │           └── product/
    │               ├── controller/
    │               └── Application.java
    └── resources/
        └── application.properties

## How to Run

1. Open the project in Spring Tool Suite or Eclipse.
2. Run the Spring Boot application.
3. Wait for the application to start on port 8080.
4. Open Postman.
5. Send a GET request to:

http://localhost:8080/products

6. Verify the response.

## Output

The service returns:

Product Service is running

## Conclusion

The Product Service was successfully developed using Spring Boot and tested through a REST API using Postman. The service demonstrates the basic implementation of a service in a Service-Oriented Architecture.
