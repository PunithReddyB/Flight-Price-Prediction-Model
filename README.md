✈️ Flight Price Prediction
This project predicts flight ticket prices using Machine Learning. It involves data preprocessing, EDA, feature engineering, and model building with algorithms like Linear Regression, Random Forest. Insights show how airline, stops, and duration impact fares, aiding price prediction.

📌 Project Overview

This project predicts flight ticket prices using Machine Learning models.
The workflow includes data preprocessing, exploratory data analysis (EDA), feature engineering, model building, and evaluation.

The goal is to analyze various flight-related factors (airline, source, destination, stops, duration, etc.) and build a predictive model that helps estimate ticket prices.

📂 Dataset

The dataset contains the following key columns:

Airline – Name of the airline

Date_of_Journey – Travel date

Source & Destination – Route information

Route – Path taken by the flight

Dep_Time & Arrival_Time – Departure and arrival times

Duration – Total travel time

Total_Stops – Number of stops in the journey

Price – Ticket price (Target variable)

⚙️ Workflow

Data Preprocessing

Handled missing values

Extracted features from date, time, and duration

Converted categorical data into numerical form

Exploratory Data Analysis (EDA)

Price distribution

Impact of airline, stops, and duration

Route-based price differences

Feature Engineering

One-hot encoding for categorical variables

Transformation of time-related features

Model Building

Linear Regression

Decision Tree

Random Forest

Gradient Boosting / XGBoost

Evaluation

Root Mean Squared Error (RMSE)

R² Score

Compared performance of multiple models

🚀 How to Run
1️⃣ Clone this repository
git clone https://github.com/your-username/flight-price-prediction.git
cd flight-price-prediction

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the notebook
jupyter notebook flight_price_besant.ipynb

📊 Results

Random Forest & Gradient Boosting models gave the best accuracy.

Flight prices depend highly on airline, number of stops, and duration.

Non-stop flights are generally more expensive compared to connecting flights.

🔮 Future Enhancements

Deploy model using Streamlit or Flask

Add hyperparameter tuning for better performance

Use real-time flight data APIs

Add features like seasonality, holidays, and demand patterns

🛠 Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebook



