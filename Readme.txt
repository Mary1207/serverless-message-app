# Serverless Message Web Application (AWS)

## Overview
This project is a fully serverless web application built using AWS services.  
Users can submit messages through a web form, store them in DynamoDB, and retrieve them dynamically.

## Architecture
Amazon S3 (Static Website)  
→ Amazon API Gateway (REST API)  
→ AWS Lambda (Python)  
→ Amazon DynamoDB  

## AWS Services Used
- Amazon S3
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- IAM (Roles & Permissions)

## Features
- Submit messages through a web form
- Store messages in DynamoDB
- Retrieve messages dynamically
- CORS configuration for cross-origin requests

## Key Learnings
- Serverless architecture design
- Lambda proxy integration with API Gateway
- DynamoDB integration with Lambda
- IAM permission management
- CORS troubleshooting

## Author
Mary