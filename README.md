✈️ British Airways Virtual Job Simulation — Booking Prediction & Lounge Analysis

A project completed as part of the British Airways Data Science Job Simulation on Forage, involving machine learning, data analysis, and operational forecasting based on real-world aviation business problems.

📌 Overview

This project contains two major components:

1. Customer Booking Prediction (Machine Learning)

Using a historical customer dataset, a classification model is built to predict whether a customer completes or does not complete a flight booking.
This helps British Airways identify patterns in booking behavior and improve marketing/conversion strategies.

2. Lounge Eligibility & Passenger Flow Analysis (Operations Analytics)

Using the British Airways Summer Flight Schedule dataset, lounge eligibility assumptions are applied to estimate how many passengers will access BA lounges at Heathrow Terminal 3 throughout the day.

🚀 Part 1: Customer Booking Prediction
🎯 Objective

Predict whether a customer will complete a booking (booking_complete = 1) or not (booking_complete = 0) using machine learning.

📊 Dataset

customer_booking.csv

50,000 rows, 14 features

Includes:

Sales channel

Trip type

Purchase lead time

Seat preference

Meals preference

Flight duration

Number of passengers

Booking outcome (target variable)

🔍 Workflow

Exploratory Data Analysis

Class imbalance identification

Visualizations and summary statistics

Data Preprocessing

Handling missing values

Encoding categorical features

Feature scaling (if required)

Model Building

Train–test split

Random Forest Classifier

Hyperparameters (default / modified)

Model Evaluation

Accuracy

Precision

Recall

F1-score

Confusion matrix

📈 Outcome

A machine learning model capable of predicting booking completion, providing insights on which features most strongly influence customer conversion behavior.

🛫 Part 2: Lounge Eligibility & Passenger Flow Forecasting
🎯 Objective

Estimate the number of travelers eligible to access BA lounges at Heathrow Terminal 3 based on:

Cabin class

Oneworld carrier flights

BA and partner airline schedules

Reasonable assumptions (status, guests, no-shows, etc.)

📊 Dataset

British Airways Summer Schedule Dataset
Contains flight schedule information including:

Flight number

Departure time

Terminal

Destination

Operating/marketing carrier

Cabin class breakdown

Aircraft type

🧩 What Was Done

Applied eligibility rules (Business, First, Oneworld Sapphire/Emerald)

Linked flights to lounges using time window rules

Estimated passenger counts per lounge and time block

Created a cleaned terminal-ready lookup sheet

Output will help BA plan:

Staffing

Food & beverage

Seating capacity

Peak-hour crowd control

📘 Key Skills Demonstrated

Data Cleaning & Preprocessing

Exploratory Data Analysis

Feature Engineering

Machine Learning (Supervised Classification)

Model Evaluation Metrics

Operational Forecasting

Working with Real-World Aviation & Business Data

Python (Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn)

🛠️ Technologies Used

Python

Jupyter Notebook

Pandas & NumPy

Scikit-Learn

Matplotlib & Seaborn

Excel / Google Sheets

Forage Simulation Environment

📎 How to Run
1. Install dependencies
pip install -r requirements.txt

2. Open the Jupyter Notebook
jupyter notebook

3. Run the notebook

Execute all cells to reproduce:

EDA

Preprocessing

Random Forest model

Evaluation metrics

Lounge eligibility analysis

📢 Results Summary
✔ Successful booking prediction model

Identifies customers likely to complete a booking

Helps improve targeted marketing and customer experience

✔ Accurate lounge passenger estimation

Supports operational decision-making

Helps optimize lounge staffing & resource allocation

🤝 Acknowledgements

This project was completed as part of the British Airways – Data Science Virtual Experience Program on Forage
.
All datasets were provided by British Airways for educational purposes.
