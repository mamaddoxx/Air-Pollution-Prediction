# 🌫️ Air Pollution Prediction using Deep Learning

A deep learning project for forecasting PM2.5 concentrations in Beijing using a CNN-LSTM time series model based on the research paper "Air pollution prediction in smart city, deep learning approach."

## 📊 Project Overview

This project analyzes air quality data from 12 monitoring stations across Beijing and builds a predictive model to forecast PM2.5 concentrations. The model uses a hybrid CNN-LSTM architecture that captures both spatial and temporal patterns in air pollution data.

## 🎯 Key Features

- **Multi-station Analysis**: Data from 12 Beijing air quality monitoring stations
- **Advanced Preprocessing**: Causal forward filling and wind direction encoding
- **Hybrid CNN-LSTM Model**: Combines Convolutional and LSTM layers for spatial and temporal feature learning
- **Comprehensive Evaluation**: MAE, RMSE, and R² metrics with visualization
- **Feature Engineering**: Spatial correlation analysis and meteorological feature integration

## Progressive Development

The forecasting pipeline has been progressively refined through causal preprocessing, training-only feature normalization, chronological validation, and consistent evaluation using MAE, RMSE, and R². It supports both 24-hour and 168-hour lookback windows.

## 🗂️ Project Structure

```
Air-Pollution-Prediction/
├── 📓 Air-Pollution Prediction in Benjing.ipynb  # Main analysis notebook
├── 📄 Air_pollution_prediction_in_smart_city,_deep_learning_approach.pdf  # Research paper
├── 📁 dataset/                                    # Raw data files
│   ├── PRSA_Data_Aotizhongxin_20130301-20170228.csv
│   ├── PRSA_Data_Changping_20130301-20170228.csv
│   └── ... (10 more station files)
├── 📁 data/processed/                             # Processed features
│   └── Aotizhongxin_features.xlsx
├── 📁 outputs/                                    # Generated model artifacts
├── 📄 requirements.txt                           # Python dependencies
└── 📄 README.md                                   # This file
```

## 🚀 Quick Start

### Prerequisites

```bash
pip install -r requirements.txt
```

### Running the Analysis

1. **Open the Jupyter Notebook**:
   ```bash
   jupyter notebook "Air-Pollution Prediction in Benjing.ipynb"
   ```

2. **Run All Cells**: Execute the notebook cells sequentially to:
   - Load and preprocess the data
   - Perform exploratory data analysis
   - Train the CNN-LSTM models
   - Evaluate model performance
   - Generate prediction visualizations

## 🔬 Technical Details

### Data Preprocessing
- **Missing Value Handling**: Causal forward filling per station; leading missing rows are dropped
- **Wind Direction Encoding**: 16-point compass converted to azimuth degrees
- **Normalization**: Min-Max scaling fitted only on the training period; held-out values may fall outside [0,1]
- **Feature Engineering**: Spatial correlation analysis across stations

### Model Architecture
```
Input Layer → Conv1D(64) → BatchNorm → Conv1D(64) → BatchNorm → 
Conv1D(32) → MaxPool1D(3) → LSTM(100) → Dropout(0.1) → 
LSTM(50) → Dropout(0.1) → Dense(1)
```

### Training Configuration
- **Optimizer**: Adam (lr=1e-3)
- **Loss Function**: Mean Squared Error
- **Callbacks**: EarlyStopping, ModelCheckpoint
- **Train/Test Split**: 80%/20% chronological split

## 📊 Dataset Information

**Source**: UCI Beijing Multi-Site Air-Quality Dataset
**Period**: March 2013 - February 2017
**Frequency**: Hourly measurements
**Stations**: 12 monitoring stations across Beijing
**Features**: PM2.5, PM10, SO2, NO2, CO, O3, Temperature, Pressure, Dew Point, Rain, Wind Direction, Wind Speed

## 🎨 Visualizations

The project includes comprehensive visualizations:
- **Missing Data Heatmaps**: Station-wise data completeness analysis
- **Correlation Matrices**: Feature and spatial correlation analysis
- **Prediction Plots**: Time series comparison of predictions vs actual values
- **Data Quality Analysis**: Temporal patterns in data availability

## Model Training and Evaluation

Run the notebook to train the 24-hour and 168-hour CNN-LSTM configurations and generate normalized-scale metrics and prediction plots in `outputs/revalidated_models/`. Evaluation should distinguish measured and forward-filled target observations.

## 📚 Research Background

This project is based on the research paper "Air pollution prediction in smart city, deep learning approach" and implements the CNN-LSTM architecture described in the paper for predicting PM2.5 concentrations in Beijing.

## 🤝 Contributing

Contributions are welcome! Please feel free to:
- Report bugs or issues
- Suggest improvements to the model architecture
- Add new visualization features
- Improve data preprocessing techniques

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Mohammad** - Air Pollution Prediction Project

## 🙏 Acknowledgments

- UCI Machine Learning Repository for the Beijing Air Quality dataset
- The authors of "Air pollution prediction in smart city, deep learning approach"
- TensorFlow and Keras communities for excellent deep learning frameworks

---

**Note**: This project demonstrates the application of deep learning techniques to environmental monitoring and air quality prediction, contributing to smart city initiatives and public health awareness.
