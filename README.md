E-commerce Product Data Analysis Project
Introduction
This project focuses on analyzing e-commerce product data obtained via web scraping. The main goal is to extract valuable business insights that can help in decision-making, such as identifying popular brands, pricing strategies, and customer sentiment. The workflow includes web scraping, data preprocessing, exploratory data analysis (EDA), unsupervised learning for clustering, supervised learning for classification, and hyperparameter tuning.
Dataset Overview
The dataset was collected by scraping product details such as product name, price, brand, ratings, and reviews from an e-commerce website. The raw dataset contained inconsistencies like missing values, duplicate records, and inconsistent formatting that required cleaning.
Data Cleaning
Data cleaning involved handling missing values, removing duplicates, and correcting inconsistent formatting. For example, prices and reviews were converted from text to numeric format, and brand names were standardized. This step ensured that the dataset was reliable and ready for further analysis.
Exploratory Data Analysis (EDA)
EDA was performed to understand the data distribution and uncover patterns. Visualizations such as count plots, boxplots, and violin plots were created to analyze brand popularity, price distribution, and customer ratings. Top-performing products and brands were identified.
Unsupervised Learning
K-Means clustering was applied to group products based on features such as price, ratings, and reviews. The elbow method was used to determine the optimal number of clusters. This analysis provided insights into product segmentation and competitive positioning.
Supervised Learning
Several classification models were applied to predict product categories or brands based on features. The models included Logistic Regression, Support Vector Machine (SVM), k-Nearest Neighbors (k-NN), Random Forest, and XGBoost. Accuracy and F1 score were used to evaluate model performance.
Model Comparison
The models were compared based on their accuracy and F1 scores. Ensemble methods such as Random Forest and XGBoost generally outperformed simpler models like Logistic Regression. The comparison highlighted the strengths and weaknesses of each algorithm.
Hyperparameter Tuning
GridSearchCV was applied to fine-tune hyperparameters for the best-performing models. This step improved the model performance by optimizing parameters such as tree depth, learning rate, and number of estimators.
Recommendations & Improvements
Based on the analysis, the following recommendations were made:
1. Focus on promoting top-rated brands and products.
2. Adjust pricing strategies based on product cluster positioning.
3. Collect additional features such as product descriptions and seller details for deeper insights.
4. Implement deep learning methods for enhanced prediction accuracy.
Conclusion
This project successfully demonstrated the end-to-end workflow of collecting, cleaning, analyzing, and modeling e-commerce data. Insights from clustering and classification can guide business strategies. Future work can include expanding the dataset, applying NLP for customer reviews, and integrating real-time dashboards.
