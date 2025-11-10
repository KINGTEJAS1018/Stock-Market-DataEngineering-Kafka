# 📈 Stock Market Real-Time Data Engineering Project using Apache Kafka & AWS

## 🚀 Overview
This project demonstrates a **real-time data engineering pipeline** that streams, processes, and analyzes live **Stock Market Data** using **Apache Kafka** and **AWS cloud services**.  

The goal is to build a **scalable, production-grade data pipeline** capable of handling streaming data in real time — from ingestion to analysis — using modern data engineering tools and best practices.

---

## 🧠 Project Objectives
- Build a **real-time data ingestion** pipeline using **Apache Kafka**.
- Stream and store live stock market data in **AWS S3** for long-term storage.
- Use **AWS Glue** to catalog and process the data automatically.
- Query data efficiently using **AWS Athena** and **SQL**.
- Demonstrate an **end-to-end cloud-based architecture** for real-time analytics.

---

## 🏗️ Architecture
Below is the high-level architecture of the project:

![Architecture Diagram](Architecture.jpg)

### 🔄 Workflow Overview
1. **Data Ingestion** — A Python producer fetches stock market data and sends it to **Kafka topics** in real time.  
2. **Streaming Layer** — **Kafka** acts as the messaging backbone, distributing data streams to consumers.  
3. **Data Storage** — Kafka consumers push the processed stream into **AWS S3** in batches or near real-time.  
4. **Data Cataloging** — **AWS Glue Crawler** scans the S3 bucket and registers metadata in the **AWS Glue Catalog**.  
5. **Data Querying** — **AWS Athena** enables SQL queries on top of S3 data for analysis and reporting.

---

## 🧰 Technologies & Tools Used

### **Programming**
- 🐍 **Python** — For data production, transformation, and Kafka integration.

### **Data Streaming**
- ⚙️ **Apache Kafka** — Real-time data ingestion and streaming platform.

### **Cloud Infrastructure (AWS)**
- ☁️ **Amazon EC2** — Kafka and Zookeeper hosting.
- 📦 **Amazon S3** — Data lake for raw and processed data storage.
- 🗂️ **AWS Glue Crawler** — Automatically detects schema and creates metadata.
- 📚 **AWS Glue Data Catalog** — Central metadata repository.
- 🔍 **Amazon Athena** — Serverless query service for analyzing S3 data using SQL.

---

## 📊 Dataset

You can use any real-time or static **stock market dataset**.  
For demonstration purposes, we use a publicly available dataset:

📁 **[indexProcessed.csv](https://github.com/darshilparmar/stock-market-kafka-data-engineering-project/blob/main/indexProcessed.csv)**

> This dataset contains processed stock index data including ticker symbols, prices, and timestamps.

---

## ⚙️ Project Components

| Component | Description |
|------------|-------------|
| **Producer Script** | Fetches or simulates real-time stock data and pushes it to Kafka topics. |
| **Kafka Broker** | Manages topics and distributes data between producer and consumer. |
| **Consumer Script** | Reads data from Kafka topics and writes it to AWS S3. |
| **AWS Glue Crawler** | Scans the data in S3 and updates the metadata catalog. |
| **AWS Athena** | Enables SQL-based analytics directly on the S3 data lake. |

---

## 🧩 Key Features
✅ End-to-End Streaming Pipeline  
✅ Real-Time Data Processing  
✅ Cloud-Native Infrastructure  
✅ Serverless Querying and Analysis  
✅ Scalable and Cost-Effective Design  

---

## 🪜 Steps to Implement

1. **Set up Kafka on AWS EC2** (Zookeeper + Kafka broker)
2. **Create Kafka Topics** for streaming stock data.
3. **Run the Producer Script** to send data into Kafka.
4. **Run the Consumer Script** to receive and store data in S3.
5. **Configure AWS Glue Crawler** to detect schema and catalog data.
6. **Query Data in Athena** using standard SQL queries.
7. **Visualize results** using your preferred BI tool (e.g., QuickSight, Tableau, Power BI).

---

## 📈 Example Use Cases
- Real-time stock price monitoring dashboards  
- Trading strategy backtesting  
- Anomaly or trend detection  
- Live alerting systems for market movements  

---

## 📂 Folder Structure (Example)
