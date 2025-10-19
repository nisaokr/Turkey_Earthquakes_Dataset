# Turkey Earthquake Analysis (1915 - February 2024)

This project provides a comprehensive analysis of earthquakes in Turkey from 1915-2024. Using data science techniques, we examine the temporal, magnitude, depth, and geographical distributions of earthquakes.

## 📊 Project Summary

- **Data Scope**: Turkey earthquakes from 1915-2024 (20,307 records)
- **Analysis Period**: 109 years of historical depth
- **Techniques**: Exploratory data analysis, statistical analysis, geographical visualization
- **Language**: Python
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn

## 🎯 Main Research Questions

1. **How has earthquake frequency in Turkey changed over time?**
2. **Which regions have higher earthquake intensity?**
3. **What is the magnitude-depth relationship?**
4. **Is the Gutenberg-Richter law valid for Turkey?**
5. **At what intervals do major earthquakes recur?**

## 📁 Project Structure

```
Turkey Earthquakes (1915 - Feb 2024)/
├── data/                                    # Data files
│   ├── turkey_earthquakes(1915-2024_feb).csv  # Original data
│   └── earthquakes_enhanced.csv               # Enhanced data
├── notebooks/                               # Jupyter notebooks
│   ├── 01_data_exploration.ipynb           # Data exploration and cleaning
│   ├── 02_eda.ipynb                        # Exploratory data analysis
│   └── 03_advanced_analysis.ipynb         # Advanced analysis and modeling
├── results/                                # Analysis results
│   └── figures/                            # Charts and visualizations
│       ├── correlation_heatmap.png
│       ├── yearly_trend.png
│       ├── ml_histogram.png
│       └── monthly_distribution.png
├── requirements.txt                        # Required libraries
└── README.md                               # This file
```

## 🚀 Installation and Usage

### 1. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 2. Run the Analysis

Execute the notebooks in sequence:

```bash
# Start Jupyter notebook
jupyter notebook

# Open the following files in order:
# 1. notebooks/01_data_exploration.ipynb
# 2. notebooks/02_eda.ipynb
# 3. notebooks/03_advanced_analysis.ipynb
```

## 📈 Key Findings

### Time Series Analysis
- **Most Active Year**: 2023 (1,878 earthquakes) - due to Kahramanmaraş earthquakes
- **Least Active Year**: 1916 (5 earthquakes)
- **Average**: 186.3 earthquakes/year
- **Last 20 Years**: 517 earthquakes/year (above historical average)
- **Seasonal Effect**: High count in February (2023 effect), no general seasonal pattern

### Magnitude Analysis
- **Strong Earthquakes (ML ≥ 6)**: 63 records (0.3%)
- **Strongest Earthquake**: ML 7.5 (2023-02-06, Gaziantep)
- **Magnitude Distribution**: Right-skewed (many small, few large)
- **Average ML**: 2.33, Median: 3.50

### Depth Analysis
- **Average Depth**: 14.7 km (shallow)
- **Median Depth**: 8.3 km (very shallow)
- **Shallow Earthquakes (0-30 km)**: 17,908 records (88.2%)
- **Depth-Magnitude Relationship**: Very weak correlation (0.092)

### Geographical Analysis
- **Most Active Regions**: 
  - Other (6,711) - border regions
  - Mediterranean (4,288)
  - Aegean (4,167)
- **Least Active**: Black Sea (21)
- **Regional Distribution**: Marmara and Aegean regions show high activity

### Gutenberg-Richter Analysis
The Gutenberg-Richter law describes the relationship between earthquake magnitude and frequency. It states that the number of earthquakes decreases exponentially with increasing magnitude, following the formula: log₁₀(N) = a - b×M, where N is the number of earthquakes with magnitude ≥ M, and b is the b-value.

- **b-value**: ~0.90 (within standard range)
- **Law Validity**: Valid for Turkey
- **Major Earthquakes**: Only 7 records with ML ≥ 7.0

## 📊 Visualizations

The project includes the following visualizations:

1. **Correlation Heatmap**: Relationships between variables
2. **Yearly Trend Chart**: Time series analysis
3. **ML Histogram**: Earthquake magnitude distribution
4. **Monthly Distribution**: Seasonal effect analysis
5. **Geographical Distribution**: Earthquake locations on Turkey map
6. **Depth-Magnitude Scatter**: Relationship analysis
7. **Regional Analysis**: Earthquake counts by region

## 🔧 Technical Details

### Libraries Used
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib/seaborn**: Visualization
- **jupyter**: Notebook environment

### Data Processing Pipeline
1. **Date Conversion**: `Olus tarihi` → datetime
2. **New Columns**: `year`, `month`, `day_of_year`, `Region`
3. **Regional Classification**: Coordinate-based region assignment
4. **Data Quality**: Missing value analysis (Mw column 64% missing)

### Analysis Methods
- **Exploratory Data Analysis (EDA)**: Basic statistics and visualizations
- **Time Series Analysis**: Annual and monthly trend analysis
- **Geographical Analysis**: Regional distribution analysis
- **Statistical Analysis**: Correlation and Gutenberg-Richter analysis

## 📋 Results and Findings

### Key Findings
- **2023 Anomaly**: Extremely high count due to Kahramanmaraş earthquakes
- **Historical Trend**: Low activity in early years, high in recent years
- **Magnitude Distribution**: Mostly small-to-medium magnitude earthquakes
- **Depth Relationship**: Magnitude is independent of depth
- **Regional Risk**: Marmara and Aegean regions show high risk

### Recommendations
- **Early Warning Systems**: Strengthen in high-activity regions
- **Building Standards**: Increase earthquake resistance
- **Education**: Public awareness programs
- **Monitoring**: Expand continuous seismic monitoring network

## 📊 Dataset Information

### Original Data
- **File**: `turkey_earthquakes(1915-2024_feb).csv`
- **Record Count**: 20,307
- **Column Count**: 15
- **Time Range**: 1915-2024

### Enhanced Data
- **File**: `earthquakes_enhanced.csv`
- **Additional Columns**: `year`, `month`, `day_of_year`, `Region`
- **Usage**: Ready-to-use dataset for analysis

## 🤝 Contributing

To contribute to this project:

1. Fork the project
2. Create a new branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push your branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 📞 Contact

For questions, please use GitHub Issues or contact via mail.
okurnisanur@gmail.com

---

**⚠️ Important Note**: This analysis is for educational and research purposes only. It does not predict earthquakes and should not replace official risk assessments. Please consult official sources for earthquake safety.