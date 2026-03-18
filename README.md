# # Country Data Clustering: K-Means & PCA
### # Unsupervised Learning | Dimensionality Reduction | Cluster Analysis

This project explores unsupervised machine learning techniques to discover natural groupings among countries based on socio-economic and health metrics. By combining dimensionality reduction with distance-based clustering, it provides a visual and mathematical approach to pattern recognition in complex datasets.

---

# # Key Implementation Details

## # Data Engineering & Dimensionality Reduction
* **Feature Scaling**: Applied `StandardScaler` to normalize the dataset, ensuring that features with larger numeric scales do not bias the distance calculations.
* **PCA Transformation**: Utilized Principal Component Analysis (PCA) to project high-dimensional country data down to exactly 2 principal components (`n_components=2`). This enables clean, interpretable 2D visualizations. 

## # Clustering Algorithms & Evaluation
* **Algorithmic Search**: Implemented both **K-Means** and **K-Medoids** clustering iteratively across a specified range of cluster sizes (`k = [3, 5, 7, 11, 13, 15]`).
* **Optimal 'k' Selection**: Calculated the **Silhouette Score** for each iteration to mathematically evaluate cluster cohesion and separation, ultimately identifying the best-performing `k`.
* **Visual Insights**: Built a custom Matplotlib plotting engine to map the PCA components, color-code the cluster assignments, and boldly mark the geometric centroids.



---

# # Technical Toolbox
* **Language**: Python 3
* **Core Libraries**: Pandas, NumPy, Matplotlib
* **Machine Learning**: Scikit-Learn (`KMeans`, `PCA`, `StandardScaler`, `silhouette_score`), Scikit-Learn-Extra (`KMedoids`)
* **Environment**: Jupyter Notebook / Python Script

---

# # Developer Information
* **Developer**: Muhammad Subhan Shahid
* **Affiliation**: National University of Computer and Emerging Sciences (FAST-NU)