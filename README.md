# Real-Time Geospatial Indexing and Querying System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Serverless-FD5750?style=for-the-badge&logo=serverless&logoColor=white" alt="Serverless"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>
</p>

A highly scalable, serverless backend on AWS to ingest and query real-time geospatial data for applications like fleet management or ride-sharing.

---

## 💡 The Problem Statement

Imagine you have thousands of delivery drivers moving around a city. A customer places an order and needs the *closest available driver* assigned instantly. How do you do that? Naively checking the distance to every single driver for every single order is computationally impossible at scale. It would be too slow, and the system would collapse. Companies need a way to perform these geospatial queries (like "find the 5 nearest drivers to this location") in milliseconds, across a constantly changing dataset of thousands of moving points.

## 🚀 The Solution: A Technical Deep-Dive

This project builds a **highly scalable, real-time backend system** on AWS that solves this problem using a distributed architecture and a clever indexing strategy called **Geohashing**.

The architecture is event-driven and serverless:

1.  **Real-Time Ingestion (Amazon Kinesis):** A fleet of vehicles constantly sends their GPS coordinates (latitude, longitude) to an **Amazon Kinesis Data Stream**. Kinesis is used as the ingestion point because it's built for high-throughput, real-time data from many sources.

2.  **Indexing & Storage (Lambda & DynamoDB):** An **AWS Lambda function** is triggered by batches of new records in the Kinesis stream. For each location update, this function:
    -   Calculates the **Geohash** for the coordinates. A geohash is a string that represents a geographic bounding box. The longer the string, the smaller the area. This brilliantly turns a 2D location search into a 1D string prefix search.
    -   Writes the driver's ID, full coordinates, and timestamp to a **DynamoDB table**. The table is indexed with the geohash as the primary key, allowing for incredibly fast lookups of all drivers within a specific geographic area.

3.  **Lightning-Fast Querying (API Gateway & Lambda):**
    -   A customer's request for a driver is sent to an **API Gateway** endpoint.
    -   This triggers a second Lambda function. This "query" function takes the customer's location, calculates its geohash, and then efficiently queries the DynamoDB table for all drivers in the same and neighboring geohash areas.
    -   This drastically narrows the search from thousands of drivers to just a handful. The function then performs a precise distance calculation on this small subset to find the absolute closest driver, returning the result in milliseconds.

4.  **Infrastructure as Code (Terraform):** The entire cloud infrastructure is defined and managed using **Terraform**, ensuring it is reproducible, scalable, and easy to manage.

## 🛠️ Tech Stack

- **Cloud Provider:** AWS
- **Core Services:** AWS Lambda, Amazon Kinesis, Amazon DynamoDB, API Gateway
- **Indexing:** Geohashing
- **Infrastructure as Code:** Terraform
- **Language:** Python
- **Core Concepts:** Serverless, Distributed Systems, Geospatial Indexing, Real-Time Data Processing

## ⚙️ Deployment

1.  Clone the repository.
2.  Navigate to the `terraform` directory.
3.  Run `terraform init` and then `terraform apply` to deploy the AWS infrastructure.
4.  Configure your client application (e.g., a simulated fleet) to send location data to the Kinesis stream.

## 📜 License

This project is licensed under the MIT License.
