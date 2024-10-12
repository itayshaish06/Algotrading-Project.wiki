# AlgoTrading Project

A Python-based algorithmic trading project leveraging **pandas** for data manipulation and **CatBoost** for machine learning model training. This project is designed to develop, test, and optimize trading strategies based on historical data.

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
	- [1. Data Fix and Sanity Check](#1-data-fix-and-sanity-check)
	- [2. Statistic Check](#2-statistic-check)
	- [3. CatBoost Preparation and Training](#3-catboost-preparation-and-training)
		- [3.1 Example Manufacturing](#31-example-manufacturing)
		- [3.2 Model Training](#32-model-training)
	- [4. Backtest and Optimization](#4-backtest-and-optimization)
- [Installation](#installation)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [License](#license)

## General Definition
Trading gap percentage - the change in price between previous day 'close' price and today's 'open' price.

## Project Definition
Trading gap percentage - 
1. Gap Up - today's 'open' price is **higher** than last day **'high'** price -> gap percentage = 
$\frac{open_i - high_{i-1}}{high_{i-1}}$
2. Gap Down - today's 'open' price is **lower** than last day **'low'** price -> gap percentage = 
$\frac{low_{i-1} - open_i}{low_{i-1}}$

## Overview

This project aims to create a robust algorithmic trading system that can identify day trading gaps that are bigger than 2% and predict if the next direction of the price will be 'Long' or 'Short'.

## Project Structure

### 1. Data Fix and Sanity Check

- **Objective:** Clean and preprocess the raw trading data to ensure quality and consistency.
- **Project's data source** - s&p stocks from wrds crsp - 1day interval 'ohlcv' data.
- **Tasks:**
	- Handle missing or null values.
	- Correct data types and formats.
	- Remove or rectify outliers and anomalies.
	- Ensure chronological order and integrity of the dataset.

### 2. Statistic Check

- **Objective:** Analyze the trading patterns to assess their potential profitability.
- **Tasks:**
	- Perform exploratory data analysis (EDA) to understand data distributions.
	- Calculate parameters:

| trade_pct | total gaps | gaps not closed | gaps closed ratio | gaps not closed ratio | Avg days till gap close | Avg drawdown of closed gaps | dd < 2% | 2% <= dd < 5% | 5% <= dd < 7% | 7% <= dd < 10% | 10% <= dd < 15% | 15% <= dd < 20% | 20% <= dd < 30% | dd >= 30% | Max drawdown | -- Avg drawdown - gaps not closed -- | Max drawdown - gaps not closed |
|-----------|------|----------------|--------------------|------------------------|--------------------------|------------------------------|---------|----------------|----------------|------------------|------------------|------------------|------------------|-----------|---------------|------------------------------------|------------------------------|
| 0-2%     |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 2-5%     |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 5-7%     |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 7-10%    |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 10-15%   |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 15-20%   |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 20-30%   |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |
| 30-100%  |      |                |                    |                        |                          |                              |         |                |                |                  |                  |                  |                  |           |               |                                    |                              |

### 3. CatBoost Preparation and Training

#### 3.1 Example Manufacturing

- **Objective:** Generate training examples that the CatBoost model can learn from.
- **Tasks:**
	- Feature engineering to create meaningful input variables.
	- Labeling data based on trading outcomes.


#### 3.2 Model Training

- **Objective:** Train the CatBoost model to predict trading price direction.
- **Tasks:**
	- Splitting data into training(2012-2016) and validation sets(2017-2019).
	- Initialize and configure the CatBoost classifier.
	- Train the model using the prepared dataset.
	- Perform hyperparameter tuning to optimize performance.
	- Validate the model's accuracy and reliability on unseen data(=validation).

### 4. Backtest and Optimization

- **Objective:** Evaluate the trading strategy's performance using historical data and optimize it for better results.

- **Tasks:**
    - Decide which stocks are going to be optimized out of the S&P stocks. We chose the best 20 profitable stocks that behaved similarly.
    - Simulate trades based on model predictions to assess profitability.
    - Calculate key performance metrics.
  
| Optimization ID | Total Return | Annualized Return | Annualized Sharpe | Sortino Ratio | Max Drawdown | Calmar Ratio |
|-----------------|--------------|-------------------|-------------------|----------------|--------------|---------------|
|                 |              |                   |                   |                |              |               |


    - Identify and mitigate potential risks.
    - Optimize strategy parameters to enhance returns and reduce losses.


## Installation

1. **Clone the Repository**

    ```bash
    git clone https://github.com/yourusername/AlgoTrading.git
    cd AlgoTrading
    ```

2. **Create a Virtual Environment**

    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3. **Install Dependencies**

    ```bash
    pip install -r requirements.txt
    ```

## Usage

1. **Data Preprocessing**

   Navigate to the `data_preprocessing` directory and run the preprocessing script.

    ```bash
    cd data_preprocessing
    python preprocess.py
    ```

2. **Statistical Analysis**

   Navigate to the `stat_analysis` directory and execute the analysis script.

    ```bash
    cd ../stat_analysis
    python analyze.py
    ```

3. **Model Training**

   Navigate to the `model_training` directory and run the training scripts.

    ```bash
    cd ../model_training
    python train_examples.py  # Example Manufacturing
    python train_model.py     # Model Training
    ```

4. **Backtesting and Optimization**

   Navigate to the `backtest` directory and execute the backtesting script.

    ```bash
    cd ../backtest
    python backtest.py
    ```

## Dependencies

- Python 3.8+
- pandas
- CatBoost
- NumPy
- scikit-learn
- matplotlib
- seaborn

*Refer to `requirements.txt` for the complete list of dependencies.*

## Contributing

Contributions are welcome! Please fork the repository and create a pull request with your enhancements.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/YourFeature`)
3. Commit your Changes (`git commit -m 'Add some feature'`)
4. Push to the Branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.
