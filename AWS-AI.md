## Overview
* d

## Definitions
* **Foundational Model (FM)**: a large, general-purpose model that is pre-trained on diverse datasets that can be fine-tuned for downstream tasks

## Cloud Services
### [Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
* Is a vulnerability management service that continuously scans workloads for software vulnerabilities and unintended network exposure
* It assesses the security and compliance of your AWS resources by performing automated security checks based on best practices and common vulnerabilities
* It can assess EC2 instances and Amazon ECR repositories to provide detailed findings and recommendations for remediation

### [AWS Artifact](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html)
* Provides on-demand access to security and compliance documents
* It **does not** identify security vulnerabilities across EC2 instances and Amazon ECR repositories or provide recommendations for remediation 

### [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
* Provides a detailed view of your AWS resource configurations
* It helps track resource configurations and changes
* It **does not** assess security vulnerabilities or compliance against specific regulations or standards
* Instead, it focuses on monitoring resource configurations for compliance with desired configurations and best practices

### [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
* Can use CloudTrail to log actions that are taken by a user, role, or service in your account
  * Actions are recorded as events in CloudTrail
* It can track user activity and changes that are made to AWS resources
* However, CloudTrail **does not** directly assess the security posture of your environment or identify potential security vulnerabilities
* Instead, CloudTrail provides a history of AWS API calls for auditing, compliance, and troubleshooting purposes


## AI Services
### [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
* A fully managed service that provides a unified API to access popular FMs
* It supports image generation models from providers such as Stability AI or AWS
* You can use Amazon Bedrock to consume FMs through a unified API without the need to train, host, or manage ML models
* This is the most suitable solution for a company that does not want to train or manage ML models for image generation

### [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html)
* Rekognition is a fully managed AI service that uses deep learning to analyze images and videos
* It can perform object-detection tasks, however, it does not modify or generate new images

### [Amazon Personalize](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html)
* Personalize is a fully managed ML service that targets recommendations, such as search results or user segments based on interaction data
* You can use it to target a marketing campaign
  * For example, it can recommend segments of users who are most likely to respond to a promotion


## SageMaker
### [Model Dashboard](https://docs.aws.amazon.com/sagemaker/latest/dg/model-dashboard.html)
* SageMaker Model Dashboard is a central place to view, search, and explore all models in an AWS account
* It provides insights into model deployment, usage, performance tracking, and monitoring

### [Role Manager](https://docs.aws.amazon.com/sagemaker/latest/dg/role-manager.html)
* Can use SageMaker Role Manager to define user permissions for ML activities

### [Model Cards](https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html)
* Can use SageMaker Model Cards to create records and to document details about ML models in a single place
* They support transparent and explainable model development by providing comprehensive, immutable documentation of essential model info

### [Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)
* SageMaker Model Monitor monitors the quality of ML models and data in production
