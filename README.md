# Weather Data Analysis & Forecasting

A comprehensive data science project that analyzes global weather patterns, air quality indicators, and develops machine learning models for temperature forecasting.

---

## 📋 Project Overview

This project analyzes the **Global Weather Repository** dataset containing 148,710+ weather observations across **211 countries** and **268 locations** worldwide. It combines exploratory data analysis (EDA), environmental impact assessment, anomaly detection, spatial analysis, and machine learning forecasting to uncover weather trends and build predictive models.

### Key Objectives

- Perform comprehensive exploratory data analysis on global weather data
- Investigate climate patterns and precipitation trends
- Assess environmental impact through air quality analysis
- Detect anomalies in weather observations
- Conduct spatial analysis of worldwide temperature distributions
- Develop accurate temperature forecasting models
- Compare multiple machine learning algorithms
- Apply feature engineering techniques to improve model performance

---

## 📊 Project Achievements

### Exploratory Data Analysis
- Analyzed 148,710 weather observations with **zero missing values** and **zero duplicates**
- Identified seasonal temperature patterns across 211 countries
- Examined relationships between weather variables and air quality indicators
- Discovered that previous-day temperature is the strongest predictor of future temperatures

### Global Analysis
- Identified top 10 hottest countries (concentrated in tropical and desert regions)
- Analyzed precipitation patterns across regions
- Performed spatial mapping of global temperature distribution using interactive Plotly visualizations

### Machine Learning Models

| Model | MAE (°C) | RMSE (°C) | R² Score |
|-------|----------|----------|----------|
| Linear Regression | 2.64 | 3.31 | 0.476 |
| Random Forest | 2.70 | 3.62 | 0.372 |
| Random Forest + Lag Features | 1.71 | 2.37 | 0.729 |
| **Ensemble Model** | **1.61** | **2.17** | **0.774** |

**Best Model:** Ensemble approach combining Linear Regression and Random Forest with lag features achieved the highest accuracy.

### Feature Engineering
- Introduced lag features (temp_lag_1, temp_lag_2, temp_lag_3) representing historical temperature data
- Improved R² score from 0.372 to 0.729 (96% improvement)
- Reduced prediction error from 3.62°C to 2.37°C (35% improvement)

### Anomaly Detection
- Applied Isolation Forest algorithm to detect unusual weather patterns
- Identified ~1% of observations as potential anomalies
- Visualized anomalies in temperature-humidity space

---

## 📁 Project Structure

```
Weather_DataAnalysis/
├── weather_forecasting.ipynb      # Main Jupyter notebook with all analyses
├── GlobalWeatherRepository.csv    # Dataset (148,710 observations)
├── requirements.txt               # Python dependencies
├── README.md                      # This file
└── .git/                          # Version control
```

---

## 🛠️ Installation & Setup

### Requirements
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Dependencies
```
pandas
numpy
matplotlib
seaborn
scikit-learn
statsmodels
plotly
jupyter
python-dotenv
```

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/duhaaly1-png/Weather_DataAnalysis.git
   cd Weather_DataAnalysis
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Open `weather_forecasting.ipynb`** and run cells sequentially

---

## 📈 Data Analysis Highlights

### Key Findings

1. **Seasonal Patterns**: Strong annual temperature cycles detected, with summer highs in June-August and winter lows in December-February

2. **Temperature-Humidity Relationship**: Negative correlation (-0.55) between humidity and UV index indicates seasonal effects

3. **Air Quality Insights**:
   - PM2.5 and PM10 show strong positive correlation (0.65)
   - Ozone levels negatively correlate with humidity
   - Temperature influences air pollutant dispersion

4. **Geographic Distribution**: Temperature strongly influenced by latitude, with tropical regions showing higher average temperatures

5. **Predictive Power of Historical Data**: Previous-day temperature accounts for majority of forecasting accuracy

---

## 🤖 Machine Learning Models

### Model Development Process

1. **Baseline (Linear Regression)**: Established initial performance benchmark
2. **Advanced ML (Random Forest)**: Captured non-linear weather relationships
3. **Feature Engineering**: Added temporal lag features to improve accuracy by 96%
4. **Ensemble Approach**: Combined multiple models for optimal performance

### Model Inputs
- Weather variables: humidity, pressure, wind speed, cloud cover, UV index
- Temporal features: year, month, day
- Lag features: temperature from previous 1-3 days

### Model Output
- Temperature prediction for Cairo (°C)

---

## 📊 Visualizations

The notebook includes:
- Time-series temperature trends
- Distribution plots and histograms
- Correlation heatmaps
- Geographic scatter plots with color-coded temperatures
- Interactive Plotly world maps
- Feature importance bar charts
- Model performance comparisons

---

## 🔬 Methodology

### 1. Data Exploration
- Statistical summary and data quality assessment
- Missing value and duplicate analysis
- Feature correlation analysis

### 2. Temporal Analysis
- Time-series decomposition
- Seasonal pattern identification
- Lag feature creation

### 3. Spatial Analysis
- Geographic coordinate mapping
- Regional clustering
- Temperature distribution by latitude

### 4. Anomaly Detection
- Isolation Forest algorithm
- Multi-dimensional anomaly identification

### 5. Feature Engineering
- Lag feature creation (1, 2, 3-day lags)
- Temporal feature extraction
- Domain-specific feature selection

### 6. Model Development
- Train-test split (80-20 split)
- Multiple algorithm comparison
- Hyperparameter tuning
- Ensemble model creation

### 7. Evaluation
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score (coefficient of determination)
- Residual analysis

---

## 📚 Key Insights & Recommendations

### Insights
1. **Short-term forecasting** is highly dependent on recent temperature history
2. **Feature engineering** significantly improves model generalization
3. **Ensemble approaches** outperform single models
4. **Environmental factors** show meaningful correlations with air quality

### Future Improvements
- Explore advanced architectures (XGBoost, LightGBM, LSTM)
- Expand forecasting to multiple cities and longer time horizons
- Incorporate external climate indicators and climate indices
- Develop interactive real-time forecasting dashboard
- Apply transfer learning across geographic regions
- Implement probabilistic forecasting with confidence intervals

---

## 💡 Technical Stack

- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn, Plotly
- **Machine Learning**: Scikit-learn
- **Notebook Environment**: Jupyter
- **Version Control**: Git, GitHub

---

## 📝 License

This project is open source and available under the MIT License.

---

## 👤 Author

**Duha Aly**  
Weather Data Analysis & Forecasting Project  
Part of PM Accelerator Data Science Program

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit pull requests.

---

## 📞 Questions & Support

For questions or support regarding this project, please open an issue on the GitHub repository.

---

**Last Updated:** June 2026

---

*This project demonstrates the practical application of data science and machine learning to real-world weather forecasting challenges, aligned with PM Accelerator's mission of bridging academic learning with industry experience.*
