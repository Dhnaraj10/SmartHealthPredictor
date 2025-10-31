# SmartHealthPredictor

A machine learning-powered health insurance premium prediction system that helps estimate annual insurance premiums based on personal and medical information.

## Overview

SmartHealthPredictor is a health analytics solution that leverages machine learning techniques to predict health insurance premiums. It provides both exploratory data analysis capabilities and a web-based interface for making predictions.

## Features

- **Data Analysis**: Jupyter notebook with comprehensive exploratory data analysis
- **Machine Learning Models**: Implementation of XGBoost regression model for premium prediction
- **Web Interface**: Streamlit-based web application for interactive predictions
- **Model Persistence**: Model saving and loading using joblib

## Project Structure

```
SmartHealthPredictor/
├── app/                 # Web application folder
│   └── app.py          # Main Streamlit application
├── data/                # Dataset folder
│   └── premiums.xlsx    # Sample insurance data
├── model/               # Trained models folder
│   └── premium_predictor_xgb.pkl  # Pre-trained XGBoost model
├── notebooks/           # Jupyter notebooks
│   └── EDA.ipynb       # Exploratory data analysis and model training
└── requirements.txt     # Python dependencies
```

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd SmartHealthPredictor
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Running the Web Application

To start the Streamlit web application:

```bash
streamlit run app/app.py
```

The application will open in your default web browser. You can input various personal and medical information to get an estimated annual insurance premium.

### Exploring the Data and Model

To explore the data analysis and model training process:

```bash
jupyter notebook notebooks/EDA.ipynb
```

## Dependencies

- Python 3.8+
- Streamlit 1.35.0
- Pandas 2.2.2
- NumPy 1.26.4
- Scikit-learn 1.4.2
- XGBoost 2.0.3
- Joblib 1.4.2
- OpenPyXL 3.1.2

## How It Works

The system uses an XGBoost regression model trained on insurance data to predict premiums. Features used for prediction include:

- Demographics (Age, Gender, Region)
- Lifestyle factors (Smoking status, BMI category)
- Financial information (Income level, Employment status)
- Medical history (Various conditions with severity scoring)
- Insurance plan type
- Family information (Marital status, Number of dependents)

## Model Performance

The XGBoost model achieves high accuracy in predicting insurance premiums with an R² score of over 0.9 on test data.

## Contributing

Contributions to improve the project are welcome. Please feel free to submit issues or pull requests.

## License

This project is for educational purposes. See LICENSE file for details.