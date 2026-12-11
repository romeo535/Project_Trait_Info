# Football Player Clustering (PCA + K-means)

First-year data analysis project at Enseirb-Matmeca (Bordeaux INP), 2025–2026.
The goal is to see whether football players can be grouped by field position using only their statistics.

## Data
- [FIFA club position prediction dataset (Kaggle)](https://www.kaggle.com/datasets/adityabhattacharya/fifa-club-position-prediction-dataset), based on EA FC / FIFA ratings
- 550 players, 68 attributes (dribbling, finishing, ball control, ...)

## Method
1. Standardize the numerical attributes
2. **PCA, written from scratch with NumPy**: covariance matrix and eigendecomposition, then a projection onto the first two principal components
3. **K-means, written from scratch** (no scikit-learn)
4. **Elbow method** to choose the number of clusters (K = 3)

## Results
- Goalkeepers form a clearly separate cluster.
- The outfield clusters go roughly from defensive to attacking profiles, but midfielders overlap with defenders and attackers.
- Next step: try a supervised model such as an SVM to separate the outfield positions better.
