# Network Intrusion Detection Analysis

This project builds a machine learning workflow for detecting network intrusions using the `train_test_network.csv` dataset.

The notebook explores network traffic records, prepares the data for modeling, trains baseline classifiers, compares model performance, and saves the best binary intrusion detection model.

## Project Goal

The goal is to classify network traffic in two ways:

- Binary classification using `label`: normal traffic vs attack traffic
- Multi-class classification using `type`: specific traffic or attack category

## Dataset

The dataset contains network-flow style records with features such as:

- Source and destination IP/port
- Protocol and service
- Connection duration
- Source and destination byte counts
- Packet counts
- Connection state
- DNS, SSL, and HTTP-related fields
- Attack labels

Dataset size:

- Rows: `211,043`
- Columns: `44`

Target columns:

- `label`
  - `0`: normal traffic
  - `1`: attack traffic
- `type`
  - Examples: `normal`, `ddos`, `dos`, `backdoor`, `injection`, `password`, `ransomware`, `scanning`, `xss`, `mitm`

## Workflow

The notebook follows these steps:

1. Load and inspect the dataset.
2. Understand the target columns.
3. Check class distribution.
4. Handle placeholder values such as `-`.
5. Separate numeric and categorical features.
6. Build preprocessing pipelines.
7. Train a Logistic Regression baseline model.
8. Train a Random Forest model.
9. Compare model performance.
10. Train and evaluate multi-class classification models.
11. Save the best binary model.
12. Test the saved model on sample records.

## Preprocessing

The preprocessing pipeline handles numeric and categorical features separately:

- Numeric features:
  - Missing values filled with median
  - Values scaled using standard scaling
- Categorical features:
  - Missing values filled with most frequent value
  - Values encoded using one-hot encoding

High-cardinality columns such as raw IP addresses, DNS queries, URIs, SSL subjects, SSL issuers, and user agents are dropped for the first baseline model.

## Models Used

The project compares:

- Logistic Regression
- Random Forest Classifier

Random Forest performed better for binary intrusion detection because it missed far fewer attack records.

Key false-negative comparison:

| Model | False Negatives |
| --- | ---: |
| Logistic Regression | 955 |
| Random Forest | 24 |

For intrusion detection, false negatives are important because they represent attack traffic predicted as normal.

## Saved Model

The best binary model is saved as:

```text
binary_intrusion_random_forest_model.pkl
```

The saved file contains the full pipeline, including preprocessing and the trained Random Forest classifier.

## How To Run

Open the notebook:

```text
network_intrusion_analysis.ipynb
```

Run the cells from top to bottom.

The notebook expects this dataset file to be present in the same directory:

```text
train_test_network.csv
```

## Main Outcome

The project successfully builds a working intrusion detection workflow.

The Random Forest model is currently the stronger binary classifier because it reduces missed attacks significantly compared with Logistic Regression.

## Future Improvements

Possible next improvements:

- Tune Random Forest hyperparameters.
- Try gradient boosting models such as XGBoost or LightGBM.
- Engineer IP-based features instead of dropping raw IP addresses.
- Create length-based features from URI, DNS query, and user-agent columns.
- Investigate minority classes such as `mitm`.
- Export prediction results to CSV.
- Add visual screenshots of model comparisons and confusion matrices.
