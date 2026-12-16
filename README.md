# Iris-Flower-Classification-KNN-KMeans
Iris flower classification using KNN and unsupervised clustering using K-Means, with data analysis and visualization.
# Iris Flower Classification Using KNN and K-Means

## Project Overview
This project explores the Iris flower dataset using Machine Learning techniques. It implements K-Nearest Neighbors (KNN) for supervised classification and K-Means for unsupervised clustering.

## Objectives
- Explore and preprocess the Iris dataset.
- Analyze class distribution.
- Train KNN classifiers with different K values.
- Compare model accuracy.
- Visualize the normalized confusion matrix.
- Apply K-Means clustering and the Elbow method.

## Algorithms Used
1. K-Nearest Neighbors (KNN)
2. K-Means Clustering

## Technologies
- Python
- Google Colab
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset
Iris flower dataset containing three species:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

## Methodology
1. Load the Iris dataset.
2. Inspect columns and class distribution.
3. Split data into 70% training and 30% testing.
4. Train KNN models using K values from 2 to 7.
5. Identify the best K based on test accuracy.
6. Visualize accuracy and normalized confusion matrix.
7. Apply K-Means clustering.
8. Use the Elbow method to examine the optimal cluster count.

## Project Files
- `IRISKNN.ipynb` – Complete Google Colab notebook.
- `Iris.csv` – Dataset.
- `requirements.txt` – Required Python libraries.

## How to Run
1. Clone or download this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open `IRISKNN.ipynb` in Google Colab or Jupyter Notebook.
4. Update the dataset path if necessary.
5. Run all cells.

## Future Improvements
- Feature scaling before KNN and K-Means.
- Compare additional classification algorithms.
- Improve model evaluation using cross-validation.

## Author
Subhadip Adak

GitHub: https://github.com/SubhadipAdak-AIML
