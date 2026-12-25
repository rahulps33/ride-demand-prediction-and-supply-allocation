# Ride Demand Analysis and Supply Allocation

**Python · Pandas · Scikit-learn · K-Means · Geospatial Analytics · Demand Prediction**

## Overview

This project explores how historical ride-request patterns can be used to understand urban mobility and improve driver allocation in a ride-hailing marketplace.

Using approximately 627K synthetic ride records representing Tallinn, Estonia, the project analyses geographic and temporal demand patterns, segments pickup locations into 84 geographic zones, and develops a historical demand baseline evaluated using a chronological holdout.

The objective is to identify areas and time periods with higher expected ride demand and explore how these insights could support data-driven driver repositioning decisions.

## Key Work

- Explored data quality, duplicate records, coordinate anomalies, and ride-value distributions.
- Analysed temporal demand patterns using timestamp-based features.
- Applied K-Means clustering to divide pickup locations into 84 geographic zones.
- Aggregated historical demand by geographic zone, weekday, and hour.
- Developed and evaluated a historical demand baseline using MAE and RMSE.
- Explored driver-facing recommendations, deployment considerations, and an experiment design for real-world validation.

## Repository Structure

```text
ride-demand-prediction-and-supply-allocation/
│
├── data/
│   ├── tallinn_ride_demand.csv
│   └── Estonia_shapefile.zip
│
├── notebooks/
│   └── ride_demand_analysis.ipynb
│
├── reports/
├── images/
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

This project uses a synthetic ride-hailing dataset representing Tallinn, Estonia.

The dataset contains approximately **627,210 ride records** covering March 1 to March 28, 2022.

The dataset includes the following columns:

| Column | Description |
|---|---|
| `start_time` | Time when the ride request was made |
| `start_lat` | Pickup latitude |
| `start_lng` | Pickup longitude |
| `end_lat` | Destination latitude |
| `end_lng` | Destination longitude |
| `ride_value` | Monetary value of the ride |

### Data Availability

The dataset is included in this repository:

`data/tallinn_ride_demand.csv`

It is synthetic data and does not represent actual customer transactions or real ride-hailing activity.

## Running the Project

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd ride-demand-prediction-and-supply-allocation
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

Open the following notebook in Jupyter:

`notebooks/ride_demand_analysis.ipynb`

Run the cells sequentially.

The notebook reads the dataset from:

`data/tallinn_ride_demand.csv`

## Scope and Limitations

The model provides a historical zone-level demand baseline; it is not a real-time dispatch optimizer.

It does not account for available driver supply or unfulfilled ride requests. Historical ride-request volume is therefore used as a proxy for demand, rather than unmet demand.

The dataset covers only 28 days. The chronological holdout provides an initial assessment of predictive performance, not proof of generalisation or business impact.

The proposed deployment approach and experiment design have not been tested in live operations.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook