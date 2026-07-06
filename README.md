# AWS IoT Air Quality Monitoring Platform

## Overview

The **AWS IoT Air Quality Monitoring Platform** is a cloud-native solution designed to collect, process, store, and visualise environmental air quality data using Amazon Web Services (AWS).

This project was inspired by my MSc Electronics & Information Technology dissertation at the University of South Wales, where I designed and implemented an AWS-based IoT solution for real-time air quality monitoring using LoRaWAN sensors and cloud services.

As I no longer have access to the original university IoT devices and The Things Stack (TTN) environment, this public portfolio version has been rebuilt using publicly available air quality data while maintaining the same cloud architecture principles and AWS design patterns.

---

# Project Objectives

- Design a scalable cloud-native data ingestion pipeline.
- Demonstrate serverless data processing using AWS.
- Build a secure and resilient cloud architecture.
- Store structured and unstructured environmental data.
- Enable SQL-based analytics and business intelligence dashboards.
- Demonstrate AWS Solution Architecture best practices.

---

# Business Scenario

Organisations and local authorities require real-time environmental data to monitor air quality, identify pollution trends, and support informed decision-making.

This solution demonstrates how AWS services can be combined to create a scalable platform capable of ingesting, storing, analysing, and visualising environmental sensor data.

Although this portfolio uses publicly available air quality data, the architecture is designed to support real IoT devices with minimal modification.

---

# Solution Architecture

The solution follows a modern serverless architecture.

```
Open Air Quality Data
          │
          ▼
     AWS Lambda
          │
          ▼
    Amazon S3 (Raw Data)
          │
          ▼
    AWS Glue Crawler
          │
          ▼
    AWS Glue Data Catalog
          │
          ▼
     Amazon Athena
          │
          ▼
 Amazon QuickSight Dashboard
```

Future enhancements will integrate AWS IoT Core and live IoT devices.

---

# AWS Services Used

- AWS Lambda
- Amazon S3
- AWS Glue
- AWS Glue Data Catalog
- Amazon Athena
- Amazon QuickSight
- AWS IAM
- Amazon CloudWatch

Future enhancements

- AWS IoT Core
- Amazon DynamoDB
- Amazon SNS
- Amazon API Gateway
- AWS CloudFormation
- Terraform

---

# Features

- Automated data ingestion
- Serverless architecture
- Cloud-native design
- Secure storage in Amazon S3
- Data cataloguing using AWS Glue
- SQL analytics with Amazon Athena
- Interactive dashboards with Amazon QuickSight
- Infrastructure designed for scalability and high availability

---

# Security

The solution follows AWS security best practices including:

- Least privilege access with AWS IAM
- Secure service-to-service communication
- Encryption at rest
- CloudWatch monitoring and logging

----

# Scalability

The architecture is designed to scale automatically using managed AWS services.

As data volumes increase:

- Amazon S3 provides virtually unlimited storage.
- AWS Lambda scales automatically.
- AWS Glue handles growing datasets.
- Amazon Athena queries large datasets without managing infrastructure.

---

# Skills Demonstrated

- AWS Solution Architecture
- Cloud Architecture
- Serverless Computing
- Data Engineering
- Cloud Storage
- Data Analytics
- Infrastructure Design
- Security Best Practices
- Technical Documentation

---

# Future Improvements

- Connect live IoT devices using AWS IoT Core.
- Deploy infrastructure using Terraform.
- Automate deployments with GitHub Actions.
- Build CI/CD pipelines.
- Add Amazon API Gateway.
- Add Amazon DynamoDB for real-time storage.
- Create operational dashboards with Amazon CloudWatch.
- Deploy a public demonstration website.

---

# Technologies

- Amazon Web Services (AWS)
- Python
- SQL
- AWS Lambda
- Amazon S3
- AWS Glue
- Amazon Athena
- Amazon QuickSight
- Git
- GitHub

---

# About This Project

This repository represents the modernised portfolio version of my MSc research project.

The original dissertation focused on integrating LoRaWAN air quality sensors with AWS cloud services for real-time environmental monitoring.

This version has been redesigned using current AWS architectural best practices and publicly available environmental data to demonstrate practical cloud engineering, solution architecture, and serverless data analytics.

---

## Author

**Kelvin Ebuka Onyeogu**

AWS Certified Solutions Architect – Associate

MSc Electronics & Information Technology

Cloud Architecture | Enterprise Infrastructure | AWS | Solution Architecture

LinkedIn:
https://www.linkedin.com/in/ebuka-kelvin-onyeogu/

GitHub:
https://github.com/kelvinkabe

