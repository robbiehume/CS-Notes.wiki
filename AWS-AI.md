## Overview
* d

## Definitions
* **Foundational Model (FM)**: a large, general-purpose model that is pre-trained on diverse datasets that can be fine-tuned for downstream tasks
* **Retrieval augmented generation (RAG)**: the process of improving the quality and consistency of LLMs by referencing an external knowledge base that is outside of the LLM's training data sources
* **Fine-tuning**: the process to further train and refine a pre-trained LLM on a smaller, targeted dataset
* **Recall-Oriented Understudy for Gisting Evaluation (ROUGE)**: a metric that you can use to evaluate the quality of text summarization and text generation
  * You **can** use ROUGE to assess the performance of an FM for text generation
* **F1 score**: can use the F1 score to evaluate a model's accuracy for binary classification
  * F1 scores use precision and recall to evaluate how accurate a model correctly classifies the correct class
  * You **cannot** use the F1 score to assess the performance of an FM for text generation
* **Reinforcement learning**: a technique to train an ML model to achieve a goal and maximize cumulative reward
  * It uses a trial-and-error process and a reward-based system
  * You **cannot** use reinforcement learning to assess the performance of an FM for text generation
### AI model issues
* **Not enough training time**: leads to low accuracy on both the training data and testing data
* **Underfitting**: when the model does not identify the relationships in the training data
  * It leads to low accuracy on both the training and testing data
* **Overfitting**: when the model learns from the training data but is unable to perform well when given new data 
### Tradeoffs of customizing an FM
* **Higher cost**, **higher implementation complexity**

## ML development pipeline
### [Data collection](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/data-collection.html)
* A step to label, ingest, and aggregate data that you will use for ML model training
* During data collection, you ingest and aggregate data from multiple sources
  * Then, you label the data
### [Model training]()
### [Model evaluation](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/model-evaluation.html)
* Can use model evaluation to evaluate a model's performance and metrics

## AI model performance techniques
### [Hyperparameter tuning](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/model-training-and-tuning.html)
* A method to adjust the behavior of an ML algorithm
### [Feature engineering](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/feature-engineering.html)
* A method to select and transform variables when you create a predictive model 
* It includes feature creation, feature transformation, feature extraction, and feature selection
* It enhances the data by increasing the number of variables in the training dataset to ultimately improve model performance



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
  * However, it **does not** directly assess the security posture of your environment or identify potential security vulnerabilities
  * Instead, it provides a history of AWS API calls for auditing, compliance, and troubleshooting purposes

### [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
* Can use CloudWatch to gather and view metrics that relate to account resources
* You can use CloudWatch to view the number of API calls to Amazon Bedrock
  * However, it **does not** provide a mechanism to examine which user made the API call
* How to monitor Amazon Bedrock by using CloudWatch: [link](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)

### [Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
* Can be used to discover, classify, and protect sensitive data that is stored in Amazon S3
* It's useful for data security 

### [AWS Trusted Advisor](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)
* Provides information on how to optimize account environments for cost and performance, while maintaining high security standards


## AI Services
### [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
* A fully managed service that provides a unified API to access popular FMs
* It supports image generation models from providers such as Stability AI or AWS
* You can use Amazon Bedrock to consume FMs through a unified API without the need to train, host, or manage ML models
* This is the most suitable solution for a company that does not want to train or manage ML models for image generation
#### Guardrails for Amazon Bedrock
* Helps you control the content that is generated by Amazon Bedrock
* Can be used to ensure that the content aligns with safety and compliance policies
* Can also be used to to avoid specific topics, filter harmful content, and monitor user inputs for violations

### [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html)
* Rekognition is a fully managed AI service that uses deep learning to analyze images and videos
* It provides features such as object and scene detection, facial analysis, and text detection
* It does not modify or generate new images

### [Amazon Personalize](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html)
* Personalize is a fully managed ML service that targets recommendations, such as search results or user segments based on interaction data
* You can use it to target a marketing campaign
  * For example, it can recommend segments of users who are most likely to respond to a promotion

### [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
* Can be used to add document text detection and analysis to applications
* Can use it to identify handwritten text, to extract text from documents, and to extract specific information from documents
* It does not provide access to FMs

### [Amazon Kendra](https://docs.aws.amazon.com/kendra/latest/dg/what-is-kendra.html)
* An intelligent search service that provides answers to questions based on the data that is provided
* It uses semantic and contextual understanding to provide specific answers
* It does not provide access to FMs

### [Amazon Q Business](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/what-is.html)
* A generative AI virtual assistant that can answer questions, summarize content, generate content, and complete tasks based on the data that is provided
* It does not provide access to FMs and is not open source

### [Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/what-is.html)
* A text-to-speech (TTS) service that can convert text into lifelike speech

### [Amazon Translate](https://docs.aws.amazon.com/translate/latest/dg/what-is.html)
* Provides translation between multiple languages
* Cannot be used to improve transcription for domain-specific speech

### [Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html)
* Can be used to convert speech into text
* You can use batch language identification to automatically identify the language of audio files
* If media contains domain-specific or non-standard terms, you can use a custom vocabulary or a custom model to improve the accuracy of the transcriptions

## Amazon SageMaker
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

### [JumpStart](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models.html)
* SageMaker JumpStart provides pre-trained, open source models for you to use
* It offers FMs that you can use for summarization and audit use cases

### [SageMaker Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html#deploy-model-options)
#### Real-time inference (lowest latency)
* Suitable for use cases with low latency or high throughput requirements
* It offers the lowest latency requirements because of the **60-second** processing times
#### Asynchronous inference (medium latency)
* Suitable for use cases with larger datasets and processing times of up to **1 hour**
* It can queue incoming requests for inference processing
#### Batch transform (highest latency)
* Suitable for offline processing when data can be processed in batches
* It can support processing times of days



