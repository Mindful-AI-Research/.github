# Machine Learning Quick Reference
<details>
<summary><b>Supervised learning (Part 1)</b></summary>

<br>

| Criterion | Decision Tree | Random Forest | Gradient Boosting (GBM) | Support Vector Machine (SVM) |
| :-- | :-- | :-- | :-- | :-- |
| Model Type | Single tree | Ensemble of trees (bagging) | Ensemble of trees (boosting) | Margin-based hyperplane classifier |
| Overfitting Tendency | High (if unpruned) | Lower (averaging many trees) | Moderate (can overfit if not tuned) | Possible if parameters poorly chosen |
| Interpretability | High | Moderate | Low | Difficult |
| Training Speed | Very fast | Reasonable | Slower than RF | Slow on very large datasets |
| Prediction Speed | Very fast | Fast | Moderate | Moderate |
| Scalability | Good | Good | Moderate | Poor on very large datasets |
| Normalization Needed | No | No | No | Yes |
| Non-linear Capability | Weak | Good | Very good | Excellent with kernel trick |
| Variable Importance | Easy to extract | Easy to extract | Easy to extract | Not native (requires permutation) |
| Typical Application | Simple interpretable models | Large-scale classification/regression | High performance competitions | Complex data, NLP, bioinformatics |

</details>

<details>
<summary><b>Supervised learning (Part 2)</b></summary>

<br>

| Criterion | k-Nearest Neighbors (kNN) | Naive Bayes | Artificial Neural Networks (ANN) | XGBoost |
| :-- | :-- | :-- | :-- | :-- |
| Model Type | Instance-based (lazy) | Probabilistic | Deep learning | Gradient boosting ensemble |
| Overfitting Tendency | Low to moderate (data-dependent) | Moderate (assumes independence) | Can overfit without regularization | Moderate to low (with tuning) |
| Interpretability | Low | Moderate | Low | Low |
| Training Speed | Very fast (training = lazy) | Very fast | Slow | Moderate to slow |
| Prediction Speed | Slow (needs distance calc) | Very fast | Fast if hardware-accelerated | Fast |
| Scalability | Poor on big data | Good | Good (with hardware support) | Good |
| Normalization Needed | Yes | No | Yes | No |
| Non-linear Capability | Good | Weak (depends on distribution) | Excellent | Excellent |
| Variable Importance | No | No | No (opaque) | Yes |
| Typical Application | Small datasets, recommender | Text classification, spam filtering | Image, speech, NLP | Structured data competitions |

</details>

<details>
<summary><b>Unsupervised learning: clustering</b></summary>

<br>

| Criterion  | K-Means  | DBSCAN  | Hierarchical Clustering  | Gaussian Mixture (GMM)  | Fuzzy K-Means  |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Model Type | Centroid-based | Density-based | Tree-based | Probabilistic (Mixture) | Centroid, fuzzy membership |
| Overfitting Tendency | Moderate | Low | Variable | Moderate | Moderate |
| Interpretability | High | Moderate | Moderate | Moderate | Moderate |
| Training Speed | Fast | Fast (small data) | Slow (large data) | Moderate | Fast |
| Prediction Speed | Very fast | Moderate | Slow | Moderate | Fast |
| Scalability | Good | Moderate | Poor (large data) | Moderate | Moderate |
| Needs Normalization | Yes | Usually not | Usually not | Yes | Yes |
| Cluster Shape Handling | Spheres | Arbitrary, any shape | Trees (any structure) | Elliptical | Spheres (soft bound) |
| Number of Clusters Input | Yes | No (auto detects) | No (decides itself) | Yes | Yes |
| Outlier Detection | Weak | Good | Weak | Weak | Weak |
| Typical Application | Customer segmentation | Image and spatial clusters | Gene expression, nested data | Density estimation, soft clustering | Market segmentation |

</details>

<details>
<summary><b>Dimensionality reduction & anomaly detection</b></summary>

<br>

| Criterion | PCA | t-SNE | Isolation Forest | Local Outlier Factor (LOF) |
| :-- | :-- | :-- | :-- | :-- |
| Model Type | Linear transform | Probabilistic mapping | Tree-based anomaly | Density-based anomaly |
| Overfitting Tendency | Low | Moderate | Low | Low |
| Interpretability | Moderate | Low | Moderate | Moderate |
| Training Speed | Very fast | Slow (large data) | Fast | Moderate |
| Prediction Speed | Very fast | Slow | Very fast | Moderate |
| Scalability | Good | Poor | Good | Moderate |
| Needs Normalization | Yes | Yes | Usually not | Usually not |
| Non-linear Capability | No | Yes | No | Yes |
| Useful For | Feature reduction, visualization | Visualization high-dim data | Outlier detection | Outlier detection |
| Typical Application | Preprocessing, compression | Data exploration, plots | Fraud, novelty detection | Data cleaning, anomaly hunt |

</details>

[← Back to the profile](https://github.com/Mindful-AI-Research)
