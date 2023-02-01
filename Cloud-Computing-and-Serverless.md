Links
* [AWS Lambda & Serverless Framework](https://www.youtube.com/watch?v=71cd5XerKss)
* [Serverless with Lambda & API Gateway | AWS BASICS](https://www.youtube.com/watch?v=CkbkMznVqQk)

***

## Serverless Architecture 
* Serverless doesn't actually mean there's no server, it means that you as the developer don't have to care about the server behind the scenes 
    * As the developer, you don't have to care about writing code for a server, creating a server, maintaining a server, or deploying a server 
    * It allows you to focus on code instead of web server infrastructure 

JAMstack (JavaScript, APIs, and Markup)
* Goal is to host things that become super fast and easy to serve to a user and easy for the developer to host 
* You use serverless functions for the host to just take care of things 

Severless Functions
* Only pay for the amount of time used or requests received by your functions 

Pros and Cons of Severless: 
* No server maintenance 
* Low cost and easy to scale 
    * Serverless functions spin up when you need them and spin don't when you don't, so you're only paying for what you use 
* **Con**: typically no access to a file system, so can't keep a state in memory 

AWS Lambda Functions:
* Event-driven approach; code functions only run when a trigger occurs
    * Ex: if a file is uploaded to an S3 storage bucket, take a certain action

AWS API Gateway:
* Allows you to create a RESTful API for AWS services (Lambda, EC2, etc.)
    * Ex: can setup an API that runs a Lambda function when you make a certain HTTP request (GET, POST, etc.)


## Cloud Computing


## AWS S3 (simple storage service) buckets 
* S3 buckets provides safe and secure object storage 
* It automatically makes copies on multiple devices at multiple facilities 
* Provides different storage classifications 
* Also provides ACL

