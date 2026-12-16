# Customer Segmentation & Behavioral Analytics – ABCDEats

## Project Overview

This project focuses on customer segmentation for ABCDEats, a food delivery platform, using Data Mining and Unsupervised Machine Learning techniques.

The main objective was to identify distinct customer groups based on their purchasing behavior and food preferences, providing actionable insights to support customer retention, engagement, and personalized marketing strategies.

Using customer data collected over a three-month period, we developed a segmentation framework based on two complementary perspectives:

Behavioral Segmentation: Identifying customer purchasing patterns, engagement levels, spending habits, and ordering frequency.

Preference Segmentation: Identifying customer groups based on cuisine preferences and food consumption patterns.

By combining both perspectives, we developed a comprehensive customer segmentation strategy, translating data-driven findings into targeted marketing recommendations.

## Project Objectives

Identify meaningful customer segments based on purchasing behavior and preferences.

Analyze customer engagement, spending patterns, and purchasing frequency.

Apply and compare different clustering algorithms.

Explore customer value through RFM (Recency, Frequency, Monetary) analysis.

Translate clustering results into actionable business and marketing strategies.

Identify opportunities to improve customer retention and long-term engagement.

## Methodology

The project followed a structured Data Mining workflow:

## 1. Data Cleaning & Preprocessing

Duplicate removal and data consistency checks.

Handling missing values using different imputation strategies, including KNN imputation.

Identification and treatment of univariate and multivariate outliers.

Categorical feature encoding and data normalization using Min-Max scaling.

## 2. Feature Engineering

Created 15 new features and transformations to capture additional customer insights, including:

Recency and Engagement Span.

Monetary Spending and Purchase Frequency.

Buyer Type (one-time vs. repeat buyers).

Spending Budget and Customer Segment.

Time-based purchasing patterns (weekdays, weekends, morning, afternoon, evening, and night).

Aggregated cuisine categories.

## 3. Feature Selection

Applied statistical techniques to identify relevant features and reduce redundancy:

Spearman Correlation.

Variance Analysis.

Correlation-based feature elimination.

## 4. Customer Analytics

Conducted complementary analyses to better understand customer behavior:

Contingency Tables to investigate relationships between purchasing and spending patterns.

RFM Analysis to classify customers based on Recency, Frequency, and Monetary Value.

## 5. Clustering & Segmentation

Algorithm

Approach

K-Means

Centroid-based clustering

Hierarchical Clustering

Agglomerative clustering

Self-Organizing Maps (SOM)

Neural network-based dimensional mapping and clustering

DBSCAN

Density-based clustering

Mean-Shift

Density-based clustering

Gaussian Mixture Models (GMM)

Probabilistic clustering

Algorithm

Approach

K-Means

Centroid-based clustering

Hierarchical Clustering

Agglomerative clustering

Self-Organizing Maps (SOM)

Neural network-based dimensional mapping and clustering

DBSCAN

Density-based clustering

Mean-Shift

Density-based clustering

Gaussian Mixture Models (GMM)

Probabilistic clustering

Models were assessed using R-squared, cluster distribution, separation, and interpretability.

The final approach selected SOMs for both behavioral and preference segmentation, followed by Hierarchical Clustering to combine the two perspectives.

## Key Results & Customer Segments
Balanced Explorers: 

Active customers with diverse food preferences and consistent engagement.
Top-Tier Customers: Most valuable and loyal customers, with high spending and frequent purchases.
Guilty Pleasure Customers: Occasional users, often one-time buyers, with a preference for snacks, sweets, and beverages.
Chill Asian Vibes: Less frequent customers with a strong preference for Asian cuisine.

## Business & Marketing Insights

Based on the identified segments, we proposed targeted marketing strategies:

Customer Retention: Loyalty programs, premium rewards, and exclusive offers for high-value customers.

Customer Re-engagement: Personalized promotions and incentives to encourage occasional customers to order more frequently.

Personalized Marketing: Campaigns based on cuisine preferences, purchasing habits, and customer location.

Revenue Growth: Tailored discounts and subscription-based loyalty initiatives to increase customer lifetime value.

## Technologies & Techniques

Programming: Python

Data Analysis: Pandas, NumPy

Data Mining: Customer Segmentation, RFM Analysis, Contingency Tables

Machine Learning: Scikit-learn, K-Means, Hierarchical Clustering, SOM, DBSCAN, Mean-Shift, Gaussian Mixture Models

Data Preprocessing: Feature Engineering, KNN Imputation, Min-Max Scaling

Evaluation & Visualization: R-squared, Silhouette Score, Inertia, t-SNE, Cluster Profiling
