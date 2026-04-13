# 🛒 Retail Sales Forecasting & Inventory Optimization System

## 📌 Project Overview

This project focuses on building an end-to-end **Retail Sales Forecasting and Inventory Optimization System** using Python and Machine Learning techniques.

The system predicts future product demand using historical sales data and generates **inventory recommendations** such as:

* Reorder Point
* Safety Stock
* Order Quantity

This helps retail businesses maintain optimal stock levels and improve operational efficiency.

---

## ❗ Problem Statement

Retail businesses often face two major challenges:

* **Overstocking** → leads to high holding costs and waste
* **Stockouts** → leads to lost sales and poor customer experience

Traditional methods rely on manual estimation, which is inefficient.

👉 This project solves this problem using **data-driven forecasting and inventory optimization techniques**.

---

## 🏭 Industry Relevance

This system is widely used by companies such as:

* Amazon
* Flipkart
* Walmart
* Reliance Retail
* D-Mart
* BigBasket

These companies use forecasting systems to:

* Predict customer demand
* Optimize warehouse inventory
* Reduce operational costs
* Improve supply chain efficiency

---

## 🎯 Objectives

* Forecast future sales using historical data
* Analyze trends and seasonality
* Optimize inventory using demand predictions
* Reduce stockouts and overstock situations
* Provide business insights through visualization

---

## 🧠 System Workflow

```
Data Collection → Data Cleaning → EDA → Feature Engineering
        ↓
Sales Forecasting Model
        ↓
Inventory Optimization Logic
        ↓
Reorder Recommendations
        ↓
Visualization & Insights
```

---

## ⚙️ Tech Stack

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Scikit-learn

### Tools

* Jupyter Notebook / VS Code
* GitHub

---

## 🏗️ Project Architecture

```
Input Data (CSV)
        ↓
Data Preprocessing
        ↓
Feature Engineering
        ↓
Machine Learning Model (Random Forest)
        ↓
Sales Forecast
        ↓
Inventory Optimization (ROP, Safety Stock)
        ↓
Output (Graphs + Recommendations)
```

---

## 📁 Folder Structure

```
Retail-Sales-Forecasting-Inventory-Optimization/
│
├── data/                  # Dataset files
├── src/
│   ├── data_processing/   # Data loading & cleaning
│   ├── features/          # Feature engineering
│   ├── models/            # ML model training & prediction
│   ├── inventory/         # Inventory logic
│   └── visualization/     # Graphs and charts
│
├── models/                # Saved models (.pkl)
├── outputs/               # Forecast results & reports
├── images/                # Screenshots for README
├── app/                   # (Optional) Streamlit dashboard
│
├── main.py
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Details

The dataset includes:

* Date
* Store ID
* Item ID
* Category
* Price
* Promotion
* Sales
* Current Stock

👉 A synthetic dataset is used to simulate real-world retail data.

---

## 🚀 How to Run the Project

### 1️⃣ Clone Repository

```
git clone https://github.com/your-username/Retail-Sales-Forecasting-Inventory-Optimization.git
cd Retail-Sales-Forecasting-Inventory-Optimization
```

### 2️⃣ Create Virtual Environment

```
py -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 4️⃣ Run Project

```
py main.py
```

---

## 📈 Output Results

### ✔ Sales Trend Visualization

* Displays sales variation over time

### ✔ Model Training

* Random Forest Regression used for forecasting
* Model saved as `.pkl` file

### ✔ Inventory Recommendations

* Reorder Point calculation
* Suggested Order Quantity

Example Output:

```
Reorder Point: 151.6
Reorder Quantity: 111.6
```

---

## 📸 Screenshots

### 📊 Sales Trend

![Sales Trend](images/sales_trend.png)

### 💻 Terminal Output

![Terminal Output](images/terminal_output.png)

### 📁 Project Structure

![Folder Structure](images/folder_structure.png)

---

## 🧪 Simulation Approach

Since real company data is not available, this project uses:

* Synthetic retail dataset
* Simulated demand patterns
* Randomized sales variations
* Seasonal and promotional effects

This mimics real-world retail scenarios effectively.

---

## 📚 Learning Outcomes

* Time-series data handling
* Feature engineering techniques
* Machine learning model building
* Inventory optimization concepts
* End-to-end project development
* GitHub project structuring

---

## 🔮 Future Improvements

* Multi-store forecasting
* Product-level forecasting
* Advanced models (ARIMA, Prophet, LSTM)
* Real-time dashboard (Streamlit)
* Integration with APIs
* Automated replenishment system

---

## 👨‍💻 Author

**Atharv Vishnudas Bunde**

---

## 🙏 Acknowledgement

Special thanks to **Umesh Sir** for guidance and mentorship throughout this project.

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it!
