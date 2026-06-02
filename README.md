# Clustering Gender Identity Measures Using K-Means

A machine learning and statistical analysis project applying **K-Means clustering** to examine multidimensional gender identity measures and their relationship with **self-esteem** and **depression** in children.

---

## Project Overview

This project used **unsupervised machine learning (K-Means clustering)** to identify meaningful groupings among children based on gender-related psychological measures.

The analysis explored whether different patterns of:

- **Gender Typicality**
- **Gender Contentedness**
- **Felt Pressure**

were associated with differences in:

- **Self-Esteem**
- **Depression**

The dataset included **195 children in grades 4–7**, and multiple clustering attempts were evaluated to determine the most meaningful structure. :contentReference[oaicite:0]{index=0}

---

## Methodology

This project combined **machine learning, dimensionality reduction, and statistical analysis**.

### Techniques Used

**K-Means Clustering**  
Used to identify naturally occurring groups based on gender identity measures.

**Elbow Method**  
Determined the optimal number of clusters for analysis.

**Principal Component Analysis (PCA)**  
Used to visualize cluster separation.

**ANOVA**  
Tested whether self-esteem and depression significantly differed across clusters.

**Pairwise T-Tests**  
Examined which cluster comparisons significantly differed.

**Feature Engineering**  
Created a **Cluster-Based Adjustment Index** to quantify differences in psychological adjustment.

---

## Key Findings

📌 A **2-cluster model** showed minimal statistical significance for self-esteem and only marginal significance for depression.

📌 Using the **Elbow Method**, a **4-cluster solution** was selected as the optimal structure.

📌 The **4-cluster model produced significant differences** in both:

- **Self-Esteem** *(F = 10.09, p < .001)*
- **Depression** *(F = 6.00, p < .001)* 

📌 **Cluster 3 demonstrated the strongest adjustment profile**, showing:

- Highest self-esteem
- Lowest depression
- Consistent psychological adjustment across participants. :contentReference[oaicite:5]{index=5}

📌 A novel **Cluster-Based Adjustment Index** was developed to better understand variability in adjustment across groups. :contentReference[oaicite:6]{index=6}

---

## Tools Used

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge)
![KMeans](https://img.shields.io/badge/K--Means%20Clustering-8E24AA?style=for-the-badge)
![PCA](https://img.shields.io/badge/Principal%20Component%20Analysis-00ACC1?style=for-the-badge)
![Statistics](https://img.shields.io/badge/ANOVA%20%26%20TTests-1E88E5?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter_Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Psychology Research](https://img.shields.io/badge/Psychology%20Research-EC407A?style=for-the-badge)

---

## Data Availability

The original dataset is **not publicly shared** due to research and privacy considerations.
## 👩‍💻 Author

**Leslie Alhakim**  
M.S. Data Science Candidate | Psychology Researcher | Healthcare Analytics  
St. John’s University

**Research Interests:**  
Machine Learning • Psychology • Healthcare Analytics • Behavioral Data Science
