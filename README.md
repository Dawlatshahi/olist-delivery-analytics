# Olist E-Commerce Order Delivery Analytics

**Status:** Work in progress  
**Author:** Farzana Asadi   
**Course:** COMP-548DL – Big Data Management and Processing (University of Nicosia)  

## Overview
A batch data engineering and analytics pipeline built on **Google Cloud Storage**, **Apache Spark on Dataproc (Spark SQL)**, and **MongoDB**. It cleans and joins the Brazilian Olist E-Commerce dataset to evaluate how delivery performance affects customer satisfaction and regional unit economics.

## Research Questions
- **Q1:** Do late deliveries (delivered after the estimated date) and interstate deliveries lead to lower review scores, and does this vary across product categories?
- **Q2:** Which product categories generate the highest revenue, and how high is the shipping (freight) cost relative to product price across categories and regions?

## Dataset
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, CC BY-NC-SA 4.0) — 9 tables, about 100k orders.

## Project Structure
- `docs/` – Project proposal and `pipeline-diagram.png`
- `notebooks/` – Data exploration and visualization notebooks
- `src/` – Spark SQL processing scripts, MongoDB ingestion, and index benchmark scripts
- `data/` – Local folder for raw Kaggle CSVs (ignored by Git)

## Tech Stack
- **Storage:** Google Cloud Storage (GCS)
- **Processing:** Apache Spark (Spark SQL) on Google Cloud Dataproc
- **NoSQL Database:** MongoDB (Docker) + Python (`pymongo`)
