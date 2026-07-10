# Multi-Domain Recommender System

This repository contains a hybrid recommendation system that suggests items across three different domains: **Food**, **Fashion**, and **Hotel**. The system is implemented in a Jupyter Notebook (`system_code.ipynb`) and uses both Collaborative Filtering and Content-Based Filtering techniques.

## Features

- **Multi-Domain Recommendations**: Provides personalized recommendations for Food, Fashion, and Hotel items.
- **Collaborative Filtering**: Uses the `surprise` library to build a User-Based Collaborative Filtering model with Pearson correlation (`KNNBasic`).
- **Content-Based Filtering**: Uses `scikit-learn` to build Item Profiles based on Bag of Words (`CountVectorizer`) for categorical features and `MinMaxScaler` for numeric features. Similarity is calculated using Jaccard distance.
- **Evaluation Metrics**: Evaluates the models using RMSE (Root Mean Square Error), MAE (Mean Absolute Error), Precision@3, and Recall@3 to measure rating accuracy and ranking quality.

## Files in the Repository

- `system_code.ipynb`: The main Jupyter Notebook containing the data preprocessing, model building, and evaluation pipeline.
- `recommendation_datasets.xlsx`: The dataset containing user information, item features, and user ratings across all three domains.
- `pptnya.pdf`: Presentation slides explaining the project.

## Technologies Used

- **Python 3.11**
- **Pandas & NumPy** (Data manipulation)
- **Scikit-Learn** (Preprocessing, MinMax Scaling, CountVectorizer, Jaccard Similarity, Train-Test Split)
- **Surprise** (Collaborative Filtering, KNNBasic, Model Evaluation)

## Installation & Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/asyzyni/user_recommendation_system.git
   cd user_recommendation_system
   ```

2. Install the required Python packages:
   ```bash
   pip install pandas numpy scikit-learn scikit-surprise openpyxl jupyter
   ```
   *(Note: The `surprise` package is installed as `scikit-surprise` via pip).*

3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook system_code.ipynb
   ```

## Model Pipeline

1. **Preprocessing**: 
   - Generates feature vectors for Content-Based Filtering.
   - Combines Bag of Words for categorical features (like food category, fashion brand, hotel facilities) and MinMax Scaling for numerical features (like spicy level, price per night).
2. **Train-Test Split**: The dataset is split with 80% for training and 20% for testing using a random state of 16.
3. **Collaborative Filtering (CF)**: Predicts user ratings based on similar users' preferences (User-Based Pearson similarity).
4. **Content-Based Filtering (CB)**: Calculates similarity between a user's liked items and unrated items using Jaccard similarity.
5. **Recommendations**: Generates a Top-3 list of items for a target user using both CF and CB approaches.

## Results & Evaluation

The system generates a clean comparison table to evaluate the accuracy and relevance of the predictions across all three domains:

| Domain  | RMSE (Error Prediksi) | MAE (Error Absolut) | Precision@3 (Relevansi) | Recall@3 (Cakupan) |
|---------|-----------------------|---------------------|-------------------------|--------------------|
| Food    | 1.5718                | 1.3592              | 0.3878                  | 0.4010             |
| Fashion | 1.6339                | 1.4059              | 0.3088                  | 0.2843             |
| Hotel   | 1.6068                | 1.3817              | 0.4354                  | 0.4600             |
