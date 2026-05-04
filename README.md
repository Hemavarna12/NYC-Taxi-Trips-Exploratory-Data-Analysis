# NYC-Taxi-Trips-Exploratory-Data-Analysis
A comprehensive exploratory data analysis (EDA) of NYC taxi trip data from January-February 2016, analyzing trip patterns, fare trends, and data quality issues.

# NYC Taxi Trips Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![PySpark](https://img.shields.io/badge/PySpark-3.0+-orange.svg)
![Databricks](https://img.shields.io/badge/Databricks-Enabled-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A comprehensive exploratory data analysis (EDA) of NYC taxi trip data from January-February 2016, analyzing trip patterns, fare trends, and data quality issues.

## 📊 Dataset Overview

**Source:** `samples.nyctaxi.trips` (Databricks sample dataset)  
**Records:** 21,932 taxi trips  
**Time Period:** January 1 - February 29, 2016  
**Columns:**
- `tpep_pickup_datetime` - Pickup timestamp
- `tpep_dropoff_datetime` - Dropoff timestamp
- `trip_distance` - Trip distance in miles
- `fare_amount` - Fare amount in USD
- `pickup_zip` - Pickup ZIP code
- `dropoff_zip` - Dropoff ZIP code

## 🔍 Key Findings

### Trip Distance Analysis
- **Median trip distance:** 1.69 miles
- **Mean trip distance:** 2.85 miles
- **Distribution:** Heavily right-skewed with most trips being short urban rides
- **Percentiles:**
  - 25th: 1.00 miles
  - 50th: 1.69 miles
  - 75th: 3.08 miles
  - 90th: 6.40 miles
- **Range:** 0 to 30.6 miles
- **Outliers:** 10.32% of trips (beyond 6.2 miles using IQR method)

### Fare Amount Trends
- **Average fare:** $12.35
- **Median fare:** $9.00
- **Range:** -$8.00 to $275.00

#### Hourly Fare Patterns
- **Highest fares:** Early morning hours (4-5 AM) at $14.73-$14.90
  - Lower demand but premium pricing
- **Lowest fares:** Morning commute (7 AM) at $11.55
- **Peak volume:** Evening rush hour (6-7 PM) with 1,455 trips
- **Pattern:** Inverse relationship between volume and pricing

### Data Quality Issues

| Issue | Count | Percentage |
|-------|-------|------------|
| Zero-distance trips | 76 | 0.35% |
| Negative fare amounts | 5 | 0.02% |
| Zero fare amounts | 5 | 0.02% |
| Trips > 3 hours | 33 | 0.15% |
| Zero duration trips | 1 | 0.00% |
| Missing values | 0 | 0.00% |
| Duplicate records | 0 | 0.00% |

**Outliers (IQR Method):**
- Trip distance: 2,263 outliers (10.32%)
- Fare amount: 1,894 outliers (8.64%)

## 📈 Visualizations

The analysis includes the following visualizations:

1. **Trip Distance Distribution**
   - Histogram showing frequency distribution
   - Boxplot for outlier detection
   - Zoomed view (0-10 miles range)
   - Cumulative distribution function

2. **Fare Amount Trends by Hour**
   - Line plot of mean and median fares by hour
   - Bar chart of trip volume by hour
   - Boxplot showing fare variability by hour
   - Bar chart with standard deviation error bars

## 🛠️ Technologies Used

- **Apache Spark / PySpark** - Distributed data processing
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **NumPy** - Numerical operations
- **Databricks** - Cloud-based analytics platform

## 🚀 Getting Started

### Prerequisites

```bash
python >= 3.8
pyspark >= 3.0
pandas >= 1.0
matplotlib >= 3.0
numpy >= 1.18
```

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/nyc-taxi-eda.git
cd nyc-taxi-eda
```

2. Install required packages:
```bash
pip install pyspark pandas matplotlib numpy
```

3. Open the notebook in Databricks or Jupyter:
```bash
jupyter notebook "NYC Taxi Trips EDA.ipynb"
```

### Running on Databricks

1. Import the notebook into your Databricks workspace
2. Attach to a Serverless cluster (recommended) or any Spark-enabled cluster
3. Run all cells sequentially

## 📝 Notebook Structure

1. **Load Data and Row Count** - Initial data loading and row count
2. **Schema Overview** - Display table schema and data types
3. **Summary Statistics** - Descriptive statistics for numeric columns
4. **Trip Distance Distribution** - Multiple visualizations of trip distances
5. **Fare Amount Trends by Hour** - Temporal analysis of fare patterns
6. **Data Quality Analysis** - Comprehensive data quality assessment

## 💡 Insights & Recommendations

### Business Insights
1. **Short trips dominate:** 50% of trips are under 1.7 miles, indicating strong urban demand
2. **Dynamic pricing opportunity:** Early morning hours command premium rates despite lower volume
3. **Peak efficiency:** Evening rush hour has highest volume with moderate pricing
4. **Long-distance market:** 10% of trips exceed 6.4 miles, representing potential airport/suburban segment

### Data Quality Recommendations
1. **Investigate negative fares:** 5 records with negative amounts need validation
2. **Zero-distance trips:** 76 trips (0.35%) may indicate cancellations or data entry errors
3. **Outlier review:** High-value transactions ($275 max fare) should be verified for legitimacy
4. **Duration anomalies:** 33 trips exceeding 3 hours warrant investigation

## 📊 Sample Results

### Summary Statistics

```
       trip_distance   fare_amount    pickup_zip   dropoff_zip
count   21932.000000  21932.000000  21932.000000  21932.000000
mean        2.852829     12.348727  10143.659493  10174.823454
std         3.439954     10.327888    343.085359    403.188555
min         0.000000     -8.000000   7002.000000   7002.000000
25%         1.000000      6.500000  10012.000000  10013.000000
50%         1.690000      9.000000  10022.000000  10023.000000
75%         3.080000     14.000000  10110.000000  10119.000000
max        30.600000    275.000000  11436.000000  11694.000000
```

## 🔮 Future Work

- [ ] Geospatial analysis using pickup/dropoff ZIP codes
- [ ] Time series forecasting for demand prediction
- [ ] Customer segmentation based on trip patterns
- [ ] Weather impact analysis on fares and trip volume
- [ ] Day of week and seasonal trend analysis
- [ ] Machine learning model for fare prediction
- [ ] Route optimization analysis

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Hema**  
📧 hema@secnora.com

## 🙏 Acknowledgments

- Databricks for providing the NYC taxi sample dataset
- NYC Taxi & Limousine Commission for original data collection
- Open-source community for excellent data analysis tools

---

**Note:** This analysis is based on a sample dataset from January-February 2016 and should not be used for current operational decisions without validation against recent data.
