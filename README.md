# Food Delivery Analytics Data Warehouse

## Overview

This project implements an end-to-end SQL Data Warehouse solution for analyzing food delivery operations. The warehouse follows a multi-layer architecture to transform raw transactional data into analytics-ready datasets for business reporting and decision-making.

## Architecture

The warehouse is organized into three layers:

### Bronze Layer
- Stores raw source data
- Preserves original records
- Serves as the ingestion layer

### Silver Layer
- Cleans and standardizes data
- Removes inconsistencies
- Applies business transformations

### Gold Layer
- Creates analytics-ready datasets
- Implements fact and dimension tables
- Supports reporting and dashboarding

## Tech Stack

- SQL Server / PostgreSQL
- SQL
- Data Warehousing
- ETL
- Data Modeling
- Star Schema Design
- Git & GitHub

## Key Features

- End-to-end ETL pipeline
- Multi-layer warehouse architecture
- Dimensional data modeling
- Fact and Dimension tables
- Business KPI reporting
- Advanced SQL transformations
- Data quality validation

## Data Model

### Fact Tables
- FactOrders
- FactSales

### Dimension Tables
- DimCustomers
- DimProducts
- DimRestaurants
- DimDate

## SQL Concepts Implemented

- Joins
- CTEs
- Views
- Window Functions
- Aggregations
- Ranking Functions
- Data Cleaning
- Query Optimization

## Business Insights Generated

- Revenue Analysis
- Customer Retention
- Order Trends
- Restaurant Performance
- Delivery Efficiency Metrics

## Project Structure

```text
datasets/
bronze/
silver/
gold/
scripts/
docs/
README.md
