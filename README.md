# Zomato Restaurant Clustering

Unsupervised machine learning on Zomato restaurant data: segment restaurants by price and customer rating, and turn the segments into pricing and targeting insights.

**Notebook:** [`zomato_project.ipynb`](zomato_project.ipynb) (outputs saved, so charts and results show on GitHub).

## Business questions

1. Do more expensive restaurants get better ratings?
2. Which kinds of restaurants attract the most customer reviews?
3. Can restaurants be grouped into clear segments that Zomato and diners can act on?

## Data

| File | Rows | Contents |
| --- | --- | --- |
| Zomato Restaurant names and Metadata | 105 restaurants | name, cost for two, cuisines, collections, timings |
| Zomato Restaurant reviews | 10,000 reviews | reviewer, review text, rating, time |

## Method

- Cleaned both files (missing values, cost and rating types) and merged reviews with restaurant metadata.
- Exploratory analysis of cost, ratings, cuisines and review volume.
- Text processing of reviews with TF-IDF; PCA for dimensionality reduction.
- Standard-scaled cost and rating, chose 3 clusters with the elbow method, and fitted K-Means.
- Evaluated clusters with the silhouette score.

## Results

- **Silhouette score: 0.51**, meaning the three segments are reasonably well separated.
- Cluster profiles by cost for two (₹):

| Segment | Records | Average cost | Range |
| --- | --- | --- | --- |
| Budget | 622 | 436 | 350–500 |
| Mid-range (mixed) | 522 | 573 | 350–800 |
| Premium | 833 | 722 | 600–800 |

## Key insights

- Higher-priced restaurants tend to receive slightly higher ratings.
- Budget restaurants attract more reviews, so they drive more customer engagement.
- The mid-range segment has the widest price spread, which suggests restaurants that compete on rating rather than price.

## Business use

- **For Zomato:** target premium restaurants for quality-focused promotions, and budget restaurants for volume and discount campaigns.
- **For diners:** filter by segment to find good value at a chosen price level.

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook zomato_project.ipynb
```

Place the two Zomato CSV files in the same folder as the notebook.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn (TF-IDF, PCA, K-Means).

---
Author: Nagubandi Gopi Mahith · [GitHub](https://github.com/Gopimahith) · [LinkedIn](https://linkedin.com/in/nagubandi-gopi-mahith)
