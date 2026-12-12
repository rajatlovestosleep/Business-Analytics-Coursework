# Business analytics coursework

I completed these ten Python notebooks at Shaheed Sukhdev College of Business Studies, University of Delhi. The [Power BI gallery](dashboards/) covers Olist and online sales.

## Customer segmentation

[Retail clustering notebook](Mall-Clustering-Practical-25180.ipynb) · I compared K-Means and Ward’s hierarchical clustering across two to ten clusters. Both favoured five groups. Four of the 200 customers changed groups, so I’d check those boundary cases before targeting a campaign.

## Classification

| Notebook | Question |
| --- | --- |
| [Bank subscriptions · logistic regression](Bank-Logistic-Regression-Practical_25180.ipynb) | How does lowering the threshold change the number of subscribers identified? |
| [Bank subscriptions · decision tree](Bank-Decision-Tree-Practical_25180.ipynb) | Which splits lead to a subscription prediction? |
| [Bank subscriptions · random forest](Bank-Random-Forest-Practical_25180.ipynb) | How does weighting the minority class affect predictions? |
| [Customer default · logistic regression](Logistic-Regression-Practical_25180.ipynb) | How do different thresholds affect precision and recall? |

In the bank logistic regression test set, lowering the threshold from 0.50 to 0.30 caught **11 of 156 subscribers** instead of **4**. False positives rose from 13 to 35. That means 22 additional unsuccessful contacts for seven more correctly identified subscribers.

## Data preparation and regression

| Notebook | Focus |
| --- | --- |
| [Assignment](Rajat_25180_Assignment.ipynb) | Descriptive statistics and visualisation |
| [Classwork 5](Classwork-5_25180.ipynb) | Exploratory analysis and visualisation |
| [Practical 3](Practical-3_25180.ipynb) | Cleaning and outlier treatment |
| [Regression practical](Regression-Practical-25180.ipynb) | Regression analysis |
| [Boston practical](Boston-Regression-Practical_25180.ipynb) | Multiple linear regression |

## Running the classification and clustering notebooks

Open Jupyter from the repository root. Install the Python packages with `python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn statsmodels openpyxl`. The original coursework datasets are excluded. If you have them, place the matching files in a local `Datasets/` folder.

| Analysis | Input file |
| --- | --- |
| Retail clustering | `Mall_Customers - Mall_Customers.csv` |
| Bank subscriptions | `bank.xlsx` |
| Customer default | `data.xlsx` |

Saved plots and metrics are visible without the datasets. I removed the raw customer previews from the saved outputs.
