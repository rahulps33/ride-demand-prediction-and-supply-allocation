# Ride Demand Analysis and Supply Allocation

**Python · Pandas · NumPy · Scikit-learn · MiniBatch K-Means · Geospatial Analytics · Demand Modelling**

## Overview

This project analyses synthetic ride-request data representing Tallinn, Estonia, to understand spatial and temporal patterns in ride demand and explore how historical demand insights could support driver repositioning decisions.

Using approximately **627K ride records** covering 28 days, the project analyses demand patterns across different hours and weekdays, segments pickup locations into **84 geographic zones** using MiniBatch K-Means clustering, and develops a historical demand baseline to estimate ride requests by zone, weekday, and hour.

The objective is to identify areas and time periods with relatively high expected demand and explore how these insights could support more informed driver positioning strategies.

The project focuses on historical demand analysis and predictive insights rather than real-time dispatch optimisation.

## Project Report

Explore the complete project analysis, including data exploration, visualisations, demand modelling, evaluation results, and driver repositioning insights.

- 📄 [View Project Report (PDF)](reports/ride_demand_analysis.pdf)
- 🌐 [View Notebook Export (HTML)](reports/ride_demand_analysis.html)

## Key Work

- **Data Quality and Preprocessing:** Inspected missing values, duplicate records, coordinate ranges, and ride-value distributions. Removed 4,564 exact duplicate records (approximately 0.73%).
- **Temporal Demand Analysis:** Examined hourly, weekday, and weekday-hour demand patterns to identify peak and low-demand periods.
- **Geographic Segmentation:** Applied MiniBatch K-Means clustering to divide pickup locations into 84 geographic demand zones.
- **Geographic Demand Analysis:** Analysed demand distribution across zones and explored hourly and weekday demand variations.
- **Historical Demand Modelling:** Developed a historical average baseline using geographic zone, weekday, and hour.
- **Model Evaluation:** Evaluated predictions using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE), with a chronological train/test split.
- **Baseline Comparison:** Compared the zone + weekday + hour model against a simpler zone-only average baseline.
- **Driver Repositioning Insights:** Identified zones with consistently higher predicted demand and explored demand-informed positioning recommendations.
- **Deployment and Experiment Design:** Proposed a potential production workflow and an A/B testing framework for evaluating the operational impact of driver recommendations.

## Repository Structure

```text
ride-demand-prediction-and-supply-allocation/
│
├── data/
│   └── tallinn_ride_demand.csv
│
├── notebooks/
│   └── ride_demand_analysis.ipynb
│
├── reports/
|   └── ride_demand_analysis.html
|   └── ride_demand_analysis.pdf
├── images/
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The project uses a synthetic ride-hailing dataset representing Tallinn, Estonia.

- **Original records:** 627,210
- **Observation period:** March 1–28, 2022
- **Number of columns:** 6
- **Geographic zones:** 84

The dataset includes the following columns:

| Column | Description |
|---|---|
| `start_time` | Time when the ride request was made |
| `start_lat` | Pickup latitude |
| `start_lng` | Pickup longitude |
| `end_lat` | Destination latitude |
| `end_lng` | Destination longitude |
| `ride_value` | Monetary value of the ride |

### Data Preprocessing

The initial data inspection identified:

- No missing values in the original dataset.
- 4,564 exact duplicate records, approximately 0.73% of the original data, which were removed.
- Some destination coordinates that appeared geographically inconsistent with the Tallinn region.
- A highly skewed ride-value distribution.

Since the dataset does not contain a unique ride identifier, it is not possible to determine whether identical records represent accidental duplicates or separate ride requests. The exact duplicates were removed as part of preprocessing.

The primary demand analysis focuses on pickup locations, timestamps, and ride counts. Destination coordinates and ride values are retained but excluded from the demand modelling.

### Data Availability

The notebook expects the dataset at:

`data/tallinn_ride_demand.csv`

The dataset is synthetic and does not represent actual customer transactions or real ride-hailing activity.

## Methodology

### 1. Temporal Demand Analysis

Analysed ride-request patterns across:

- Hour of the day.
- Day of the week.
- Weekday and hourly combinations.

The analysis identified **16:00** as the peak demand hour and **03:00** as the lowest-demand hour across the observation period. Saturday recorded the highest total demand among the weekdays.

### 2. Geographic Demand Segmentation

Applied **MiniBatch K-Means** clustering to pickup coordinates to create 84 geographic demand zones.

The analysis explored:

- Geographic distribution of pickup locations.
- Total ride demand across zones.
- Hourly demand patterns across geographic zones.
- Weekday demand variations across zones.
- Peak-demand zones by hour and weekday.

Zone 11 recorded the highest total demand, accounting for approximately 5.58% of all cleaned records.

### 3. Historical Demand Modelling

Aggregated ride requests by geographic zone, date, and hour. A complete zone-date-hour dataset was created, including periods with zero ride requests.

The model estimates expected ride demand using historical averages grouped by:

- Geographic zone.
- Day of the week.
- Hour of the day.

A chronological split was used to evaluate the model on future dates not included in training.

| Dataset | Period | Share |
|---|---|---:|
| Training | March 1–21, 2022 | 75% |
| Testing | March 22–28, 2022 | 25% |

### 4. Model Evaluation

The zone + weekday + hour historical average baseline was compared against a simpler zone-only average baseline.

| Model | MAE | RMSE |
|---|---:|---:|
| Zone Average Baseline | 5.94 | 10.07 |
| Zone + Weekday + Hour Baseline | **3.34** | **5.05** |

The more detailed baseline achieved:

- Approximately **43.8% lower MAE**.
- Approximately **49.9% lower RMSE**.

The results indicate that incorporating temporal patterns alongside geographic information provides more accurate demand estimates than using geographic averages alone.

However, the model tends to underestimate demand during high-demand periods. The evaluation covers only seven test days, so the results should be treated as an initial assessment rather than evidence of long-term forecasting reliability.

## Project Visualisations

### 1. Temporal Demand Analysis

**Ride Demand by Hour of Day**

Shows how ride requests vary throughout the day and helps identify peak and low-demand periods.

![Ride Demand by Hour](images/Ride%20Demand%20by%20Hour%20of%20Day.png)

**Ride Demand by Day of Week**

Compares total ride demand across different weekdays.

![Ride Demand by Weekday](images/Ride%20Demand%20by%20Day%20of%20Week.png)

**Average Ride Demand by Weekday and Hour**

Highlights how hourly demand patterns differ across weekdays.

![Demand by Weekday and Hour](images/Average%20Ride%20Demand%20by%20Weekday%20and%20Hour.png)

### 2. Geographic Demand Analysis

**Geographic Distribution of Ride Pickups**

Visualises the spatial distribution of ride pickup locations across Tallinn.

![Geographic Distribution of Pickups](images/Geographic%20Distribution%20of%20Ride%20Pickups.png)

**Top 15 Geographic Zones by Ride Demand**

Identifies the geographic zones with the highest overall ride demand.

![Top Geographic Zones](images/Top%2015%20Geographic%20Zones%20by%20Ride%20Demand.png)

### 3. Demand Modelling and Predictions

**Actual vs Predicted Hourly Ride Demand**

Compares actual ride demand against the predictions generated by the historical demand baseline.

![Actual vs Predicted Demand](images/Actual%20vs%20Predicted%20Hourly%20Ride%20Demand.png)

**Predicted Hourly Demand Across High-Demand Zones**

Shows how predicted demand varies throughout the day across selected high-demand geographic zones.

![Predicted Demand Across Zones](images/Predicted%20Hourly%20Demand%20Across%20High-Demand%20Zones.png)

## Driver Repositioning Insights

The predicted demand estimates were used to identify geographic zones that frequently appear among the top three highest-demand zones across different hours.

Key observations include:

- **Zone 1:** Frequently ranks among the highest-demand zones during daytime hours.
- **Zone 11:** Records the highest average predicted demand of approximately 70.95 requests per hour and frequently ranks first.
- **Zones 45 and 47:** Appear consistently among the higher-demand zones across different hours.
- **Zone 73:** Shows relatively high predicted demand, particularly during late-night periods.

A demand heatmap was also developed to examine how predicted demand changes across the highest-ranking zones throughout the day.

These findings illustrate how historical demand estimates could support time-dependent driver positioning recommendations. However, predicted demand alone cannot establish whether a zone requires additional drivers.

## Deployment Strategy

A potential production implementation could periodically process ride-request information, estimate demand across geographic zones, and make repositioning recommendations available through a driver application.

The proposed architecture includes:

- **Data Pipeline:** Collecting ride-request information through a streaming or batch-processing system.
- **Data Processing:** Cleaning records, extracting temporal features, and assigning pickup locations to predefined zones.
- **Demand Estimation:** Generating zone-level demand estimates for upcoming time periods.
- **Recommendation Generation:** Ranking geographic zones based on predicted demand.
- **Driver Communication:** Displaying suggested positioning zones through a driver application.
- **Monitoring:** Tracking prediction accuracy and operational performance.

This project is a historical analysis and modelling prototype. It does not include a live data pipeline, production model serving, or driver application integration.

## A/B Testing and Experiment Design

A proposed controlled experiment is outlined to evaluate whether demand-informed driver repositioning recommendations improve marketplace efficiency.

The experiment compares:

- **Control Group:** Drivers continue using the existing platform experience without additional demand-based recommendations.
- **Treatment Group:** Drivers receive recommendations suggesting geographic zones with higher expected demand.

Proposed success metrics include:

- Ride fulfilment rate.
- Average passenger waiting time.
- Driver utilisation.
- Completed rides per active driver-hour.
- Driver earnings per active hour.
- Empty driving distance.

The experiment design also considers randomisation, geographic differences, and potential spillover effects between drivers.

**Note:** This is a proposed experiment design. No live A/B test has been conducted as part of this project.

## Scope and Limitations

- **Synthetic Dataset:** The analysis uses synthetic ride-request data rather than actual operational ride-hailing records.
- **Limited Observation Period:** The dataset covers only 28 days, limiting the ability to capture seasonal variations and longer-term demand trends.
- **Geographic Segmentation:** The choice of 84 clusters provides a practical segmentation for this analysis but has not been established as the optimal number of zones.
- **Baseline Model:** The historical average model provides a starting point rather than an advanced forecasting solution.
- **No Driver Supply Information:** Driver availability and vehicle locations are not included, so actual supply-demand imbalances cannot be measured.
- **No Unfulfilled Request Data:** Historical ride-request volume is used as a proxy for demand rather than unmet demand.
- **No Real-Time Integration:** The proposed deployment architecture and driver recommendations have not been implemented in a live environment.
- **Experiment Not Conducted:** The A/B testing strategy is a proposed evaluation framework; no operational experiment has been performed.

## Future Improvements

Potential extensions include:

- Collecting a longer period of ride-request data.
- Exploring advanced forecasting approaches such as Random Forest, Gradient Boosting, and time-series models.
- Evaluating alternative geographic clustering configurations.
- Incorporating driver availability, vehicle locations, and unfulfilled ride requests.
- Developing a real-time demand prediction pipeline.
- Integrating recommendations into a driver-facing application.
- Conducting controlled experiments to measure improvements in ride fulfilment, passenger waiting time, and driver utilisation.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- MiniBatch K-Means
- Jupyter Notebook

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

### 3. Verify the dataset location

Ensure the dataset is available at:

`data/tallinn_ride_demand.csv`

### 4. Run the notebook

Open the following notebook in Jupyter:

`notebooks/ride_demand_analysis.ipynb`

Run the cells sequentially to reproduce the analysis.

---

## Conclusion

This project demonstrates how historical ride-request data can be transformed into geographic and temporal demand insights.

By combining geographic clustering with historical demand modelling, the analysis establishes a baseline for estimating ride requests across different locations and time periods. The resulting insights illustrate how predictive analytics could support more informed driver positioning decisions.

Further validation using longer observation periods and operational driver-supply data would be necessary before implementing the approach in a live ride-hailing environment.