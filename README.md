# Satellite Scene Clustering

An unsupervised computer vision project that clusters six land-cover and built-environment classes from satellite images. The notebooks extract color, texture, edge, and intensity statistics, then compare K-means, DBSCAN, mean shift, and agglomerative clustering.

## Run

Use Python 3.11 or 3.12. Create `data/train/` and `data/test/` with the original course images grouped in the following class directories under each split.

~~~text
beach/
dense_residential/
desert/
forest/
intersection/
sea_ice/
~~~

Install the dependencies and start Jupyter from the repository root.

~~~sh
python -m pip install -r requirements.txt
jupyter lab
~~~

1. Run [feature extraction](notebooks/01-extract-image-features.ipynb). It saves `data/image_features.csv`.
2. Run [clustering and evaluation](notebooks/02-cluster-and-evaluate.ipynb). It fits and compares the clustering methods, visualizes the embeddings, and writes sampled test assignments to `outputs/test-assignments.csv`.

The [course report in Persian](reports/course-report.fa.pdf) describes the feature engineering, model comparison, and evaluation. The course run's K-means results are summarized below.

![Archived K-means class comparison](results/kmeans-class-heatmap.png)
