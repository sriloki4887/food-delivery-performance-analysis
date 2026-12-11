# Food Delivery Performance Analysis

An end-to-end data analytics project exploring food delivery performance using Python, SQL, Pandas, Matplotlib, Seaborn and Plotly.

## Project Overview

This project analyses a food delivery dataset containing 45,584 records to understand the factors associated with delivery time.

The analysis explores how traffic conditions, weather, vehicle types, city categories and delivery partner ratings relate to delivery performance.

The objective is to identify operational patterns and provide data-driven recommendations for improving delivery efficiency.

## Business Questions

- How long do deliveries take on average?
- How does traffic density affect delivery time?
- Which weather conditions are associated with longer deliveries?
- Which vehicle types have the lowest average delivery time?
- How does delivery performance differ between city categories?
- What patterns exist between delivery partner ratings and delivery time?

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- SQL and SQLite
- Google Colab
- GitHub

## Project Workflow

1. Dataset loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Delivery time distribution and outlier analysis
5. Traffic and weather analysis
6. Delivery partner rating analysis
7. Vehicle and city performance analysis
8. Distance analysis
9. SQL-based analysis using SQLite
10. Interactive dashboard development

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total deliveries | 45,584 |
| Average delivery time | 26.29 minutes |
| Fastest recorded delivery | 10 minutes |
| Slowest recorded delivery | 54 minutes |

## Key Findings

### 1. Traffic Analysis

| Traffic condition | Average delivery time |
|---|---:|
| Low | 21.27 min |
| Medium | 26.70 min |
| High | 27.24 min |
| Jam | 31.18 min |

Deliveries during traffic jams took approximately 9.91 minutes longer on average than deliveries under low traffic conditions.

![Traffic Analysis](traffic_delivery_analysis.png)

### 2. Weather Analysis

| Weather | Average delivery time |
|---|---:|
| Cloudy | 28.92 min |
| Fog | 28.91 min |
| Windy | 26.12 min |
| Sandstorms | 25.88 min |
| Stormy | 25.87 min |
| Sunny | 21.86 min |

Cloudy and foggy conditions had the highest average delivery times in this dataset.

![Weather Analysis](weather_delivery_analysis.png)

### 3. Vehicle Performance

| Vehicle type | Average delivery time |
|---|---:|
| Electric scooter | 24.47 min |
| Scooter | 24.48 min |
| Bicycle | 26.43 min |
| Motorcycle | 27.61 min |

Electric scooters and scooters had the lowest average delivery times among the vehicle categories analysed.

![Vehicle Performance](vehicle_type_performance.png)

### 4. City Performance

| City category | Average delivery time |
|---|---:|
| Urban | 22.98 min |
| Metropolitian | 27.31 min |
| Semi-Urban | 49.73 min |

Semi-Urban deliveries had the highest average delivery time. However, this category contains only 164 records, so the result should be interpreted cautiously.

![City Performance](city_delivery_performance.png)

### 5. Delivery Time Distribution

![Delivery Time Distribution](delivery_time_distribution.png)

The dataset also includes delivery time boxplot analysis, distance analysis, delivery partner ratings and top delivery partner comparisons.

## Interactive Dashboard

The project includes an interactive dashboard developed using Plotly.

**[View Dashboard HTML file](Food_Delivery_Interactive_Dashboard.html)**

To use it interactively, download the HTML file and open it in a modern web browser.

## Project Files

| File | Description |
|---|---|
| `Food_Delivery_Performance_Analysis.ipynb` | Complete Python analysis notebook |
| `Food_Delivery_Interactive_Dashboard.html` | Interactive Plotly dashboard |
| `traffic_delivery_analysis.png` | Traffic analysis chart |
| `weather_delivery_analysis.png` | Weather analysis chart |
| `vehicle_type_performance.png` | Vehicle analysis chart |
| `city_delivery_performance.png` | City performance chart |

Additional charts are available in the repository.

## Business Recommendations

- Consider traffic conditions when planning delivery routes and estimated delivery times.
- Review delivery planning during foggy and cloudy weather.
- Evaluate vehicle allocation using delivery performance and operational costs.
- Investigate the Semi-Urban delivery segment further, using additional data.
- Monitor delivery partner performance and customer ratings together.

## Important Limitations

- These findings describe associations in the available dataset and do not establish causation.
- The Semi-Urban category has a relatively small sample.
- Rating data contains some unusual values; rating analysis should be interpreted cautiously.
- Average delivery times alone do not account for order complexity, route conditions or other operational factors.

## Dataset

Dataset: [Zomato Delivery Dataset – Hugging Face](https://huggingface.co/datasets/allenborochin/zomato_delivery_EDA)

## Author

**Lokeswari Yaratapalli**

MSc Data Science | Aspiring Data Analyst

- GitHub: [sriloki4887](https://github.com/sriloki4887)

---

If you find this project useful, feel free to explore the notebook and interactive dashboard.
