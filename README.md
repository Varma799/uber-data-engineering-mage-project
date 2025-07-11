# Uber Data Analytics | Modern Data Engineering GCP Project

## Introduction
This project dives into the world of Uber data analytics using modern data engineering practices on Google Cloud Platform (GCP). The implementation leverages tools like Mage.ai for building an ETL pipeline, BigQuery for data warehousing, Looker Studio for data visualization, and Cloud Storage for managing data throughout the process.

## Architecture
![Project Architecture](architecture.jpg)

## Technology Used
1. Programming Language - Python
2. Scripting Language - SQL
3. Google Cloud Platform
   - BigQuery
   - Cloud Storage
   - Looker Studio
   - Compute Instance
4. Mage.AI (modern data pipeline tool)

Modern data Pipeline Tool: https://www.mage.ai/

Contribute to the Mage project here: https://github.com/mage-ai/mage-ai

## Dataset Used
TLC Trip Record Data
Yellow and green taxi trip records include fields capturing pick-up and drop-off dates/times, pick-up and drop-off locations, trip distances, itemized fares, rate types, payment types, and driver-reported passenger counts. 

The dataset used for this implementation can be found here: https://github.com/darshilparmar/uber-data-engineering-mage-project/blob/main/data/uber_data.csv

### More Info About Dataset
1. Original Data Source - https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
2. Data Dictionary - https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf

## Data Model
![Data model image](data_model.jpeg)

## Scripts for project
1. [Extract Python File](mage-files/extract.py)
2. [Load Python File](mage-files/load.py)
3. [Transform Python File](mage-files/transform.py)

## Project Resources
This project follows the architectural patterns demonstrated in the following tutorial:
Video Link - https://www.youtube.com/watch?v=WpQECq5Hx9g

## Maintainer
Umapathi Varma
Senior Data Engineer
Email: umapathivarma.26@gmail.com
LinkedIn: www.linkedin.com/in/umapathiv

### About the Developer
I am a Senior Data Engineer with over 6 years of experience designing ETL pipelines, lakehouse platforms, warehouses, and analytics solutions across GCP, Azure, and AWS. I specialize in Python, SQL, Spark, and cloud-native orchestration to deliver reliable batch and streaming capabilities for production workloads at scale. My core expertise includes PySpark, Delta Lake, and building robust data architectures that drive business insights.