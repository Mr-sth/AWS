# EC2, ECS and Serverless: Three Ways to Run an Application on AWS
 
By Mrsth · 27 December 2026
 
For an application to run, we need three things:
 
1. An application
2. Something to host and run it
3. A database to store the application’s data
 
On AWS, we can put these together in different ways. Here are three.
 
## Plan 1: EC2 (Elastic Compute Cloud)
 
EC2 is a virtual server that hosts our application. We manage it ourselves.
 
- **Load balancer:** shares visitors between our servers, so no single server gets overloaded.
- **NAT Gateway:** lets our private servers connect out to the internet, for example to download updates. Outsiders cannot start a connection to them.
- **RDS for MySQL:** the database that stores our data.
 
## Plan 2: ECS (Elastic Container Service)
 
Here our application runs inside containers, and ECS runs and manages them. This management is called orchestration.
 
- **Fargate:** runs the containers without us managing any servers.
- **ECR (Elastic Container Registry):** stores our container images.
- **Load balancer and NAT Gateway:** do the same jobs as in Plan 1.
- **RDS for MySQL:** stores our data.
 
## Plan 3: Serverless
 
We do not worry about servers, because AWS takes care of them. In our setup, we do not add a load balancer or NAT Gateway.
 
- **S3:** stores the website files, such as pages, images and styles.
- **CloudFront:** delivers those files quickly from a location near the user.
- **API Gateway:** the front door of the backend. It receives requests and passes them to Lambda.
- **Lambda:** runs our application code when a request arrives.
- **DynamoDB:** the database that stores our application’s data.
 
## The three plans side by side
 
| Job | EC2 | ECS | Serverless |
| --- | --- | --- | --- |
| Web files | EC2 | Fargate | S3 and CloudFront |
| Receive requests | Load balancer | Load balancer | API Gateway |
| Run application code | EC2 | Fargate | Lambda |
| Store data | RDS | RDS | DynamoDB |
 
## In short
 
With EC2, we manage the servers. With ECS on Fargate, we manage containers and AWS manages the servers. With serverless, we mainly write the code and set up the services.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/328c0315-3101-40dd-999c-b3231aff63bd" />

 
