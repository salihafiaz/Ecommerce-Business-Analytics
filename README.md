# Ecommerce-Business-Analytics
End-to-end e-commerce analytics project using R, SQL and Excel to analyze customer purchasing behaviour, evaluate delivery performance and develop machine learning models for late delivery prediction.

# E-Commerce Business Analytics & Predictive Modelling

## Project Overview

This project applies exploratory data analysis and
machine learning techniques to the Brazilian Olist
e-commerce dataset to identify customer purchasing
patterns, evaluate delivery performance, and predict
late deliveries.

The objective was to translate raw transactional data
into actionable business insights that support
operational efficiency, customer satisfaction,
and customer retention.

## Tools & Technologies

- R / RStudio
- SQL / SQLite Studio
- Microsoft Excel
- ggplot2
- dplyr
- MASS
- rpart
- rpart.plot
- randomForest

## Dataset

- Brazilian Olist E-Commerce Dataset
- Over 99,000 source data records
- Over two years of transactional data
- Multiple relational database tables, including
  orders, order items, customers, sellers, products,
  and product category translations

## Data Preparation & Transformation

- Integrated six relational database tables using SQL.
- Created analytical variables using JOIN statements
  and conditional logic.
- Exported SQL query results into CSV files.
- Transformed purchase and delivery timestamps.
- Removed missing and inconsistent delivery records.
- Converted categorical variables into appropriate
  formats for statistical modelling.
- Partitioned datasets into training and testing sets.

## Goal 1: Exploratory Data Analysis

### Customer Purchasing Behaviour

Analyzed purchasing activity by day of the week
and time of day using R and ggplot2.

Key findings:

- Monday recorded the highest purchasing activity.
- Saturday recorded the lowest purchasing activity.
- The evening category (12 PM to 7 PM) recorded
  the highest purchasing activity.

These insights can support promotional scheduling,
inventory planning, and targeted marketing strategies.

### Delivery Performance

Calculated average delivery times based on the day
an order was placed.

Key findings:

- Orders placed earlier in the week generally
  experienced shorter delivery times.
- Friday orders experienced the longest average
  delivery times.
- Delivery patterns may inform logistics planning
  and operational resource allocation.

## Goal 2: Predictive Analytics

Developed and evaluated four machine learning
classification algorithms in R to predict whether
an order would be delivered late.

### Models Evaluated

1. K-Nearest Neighbours (KNN)
2. Linear Discriminant Analysis (LDA)
3. Decision Tree
4. Random Forest

### Model Development & Evaluation

- Feature engineering
- Variable selection
- Hyperparameter tuning
- Training and testing datasets
- Confusion matrix analysis
- Classification accuracy and error rates
- Class imbalance analysis
- Cross-validation
- Decision tree pruning
- Variable importance analysis

## Model Performance

| Model | Reported Test Accuracy |
|---|---:|
| K-Nearest Neighbours | 91.47% |
| Linear Discriminant Analysis | 92.28% |
| Tuned Decision Tree | 62.09% |
| Random Forest | 92.55% |

## Key Findings

- Product weight and freight value emerged as
  important predictors in the Random Forest analysis.
- Class imbalance significantly affected model
  performance.
- High classification accuracy did not necessarily
  indicate effective identification of late deliveries.
- Adjusting class priors improved the Decision Tree's
  ability to identify late shipments.
- Random Forest achieved the highest reported
  overall test accuracy.

## Business Recommendations

- Schedule promotional campaigns around peak
  purchasing periods.
- Align inventory and operational resources with
  customer demand patterns.
- Investigate delivery delays associated with
  orders placed later in the week.
- Explore predictive analytics to proactively
  identify potential delivery delays.
- Improve customer retention through proactive
  communication and targeted compensation.

## Limitations & Future Improvements

- Address class imbalance through resampling
  or cost-sensitive classification.
- Evaluate precision, recall, and F1-score alongside
  overall classification accuracy.
- Use consistent training and testing partitions
  across all models.
- Exclude actual delivery information from predictors
  to prevent data leakage.
- Validate models before operational deployment.
- Verify whether purchasing counts represent
  unique orders or individual order items.

## Skills Demonstrated

- Business Analytics
- Machine Learning
- Predictive Modelling
- Exploratory Data Analysis
- Relational Database Querying
- Data Cleaning & Transformation
- Statistical Analysis
- Data Visualization
- Business Process Improvement
- Data-Driven Decision-Making

## Academic Context

OM 420 – Business Analytics

Alberta School of Business | University of Alberta

Completed as a collaborative academic project.
