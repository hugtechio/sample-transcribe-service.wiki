# Before use for this repo
Welcome to this repository!
This repository is things to learn how to make an Event-Driven-Based Web Service.

This content was also things to be used at the [AWS community workshop in Haarlem on 25th October 2022](https://awsug.nl/events/2022/10/25/lets-build-an-event-driven-saas-with-payment/).

# Summary
In this repository, You will make a small SaaS that is some kind of audio transcribing service.
"Transcribing" means Speech To Text (STT).
This is to make text what people said in the audio file.

# Requirements
- [AWS](https://aws.amazon.com/) account
- [Stripe](https://stripe.com/) account

# Customer (simplest) story
1. Customer buys a product.
2. Service sends a link to upload an audio file.
3. Customer upload an audio file.
4. Service transcribes the audio file, then the service sends a link to download the result of transcribing. 
5. Customer downloads the result from the link.

# Development steps
This is a short describing what you will do. Don't worry. All the details are in every part.

## 1. Working on Stripe Dashboard
You will configure the product and payment page on Stripe.
Price, Type(Subscription or One-Time purchase), Tax, etc ...

- Create a product.
- Create a PaymentLink of the product.
- Configure a Webhook.

## 2. Working on AWS Dashboard, AWS CLI, AWS CDK, AWS SAM, or AWS CloudFormation.
You will configure the business logic of this service on AWS.
Storage, Workflow, CDN, Mail, etc...

- Create Amazon EventBridge EventBus.
- Create and configure some Amazon S3 buckets.
- Create some StateMachines of AWS StepFunctions.
- Configure Amazon Simple Email Service.
- Create some AWS Lambda Functions.
- Configure CloudFront. 
- (Optional) Create DynamoDB table.
