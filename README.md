# 🏡 Housing Price Prediction

An end-to-end Machine Learning project to predict housing prices using key real estate features. This project focuses on data preprocessing, statistical feature selection (ANOVA), model training, evaluation, and comparisons between Linear Regression and Random Forest models.

---

## 📁 Project Structure

```text
Housing_price_prediction_I/
├── Dataset/
│   └── Housing.csv                  # Raw dataset containing housing features
├── Notebook/
│   └── House_Price_Prediction.ipynb # Jupyter Notebook detailing EDA, feature engineering, and model training
├── charts/
│   ├── heatmap_corelation.png       # Correlation heatmap of final features
│   ├── price_histogram.png          # Price distribution histogram
│   └── predicted_vs_actual_price.png# Predicted vs. Actual prices scatter plot
├── workflow/
│   └── 📋 Internship Project — Week 1.pdf # Project guidelines and instructions
├── summary/
│   └── summary.pdf                  # Report summary of results and findings
└── README.md                        # Documentation of the project
```

---

## 📊 Dataset Overview

The dataset (`Dataset/Housing.csv`) contains **545 records** with the following **13 features**:

| Feature Name | Type | Description |
| :--- | :--- | :--- |
| `price` *(Target)* | Numeric | Price of the house |
| `area` | Numeric | Total area of the house (sq ft) |
| `bedrooms` | Numeric | Number of bedrooms |
| `bathrooms` | Numeric | Number of bathrooms |
| `stories` | Numeric | Number of stories/floors |
| `mainroad` | Categorical | Connection to the main road (yes/no) |
| `guestroom` | Categorical | Presence of a guest room (yes/no) |
| `basement` | Categorical | Presence of a basement (yes/no) |
| `hotwaterheating` | Categorical | Presence of hot water heating (yes/no) |
| `airconditioning` | Categorical | Presence of air conditioning (yes/no) |
| `parking` | Numeric | Number of parking spots available |
| `prefarea` | Categorical | Located in a preferred area (yes/no) |
| `furnishingstatus` | Categorical | Furnishing state (furnished / semi-furnished / unfurnished) |

---

## ⚙️ Data Preprocessing & Feature Engineering

1. **Outlier Detection & Removal**:
   - Analyzed the target variable (`price`) using boxplots.
   - Identified significant outliers and handled them using the **IQR (Interquartile Range) Method**.
   - Dataset size went from **545** to **530 rows**, securing cleaner data for modeling.
2. **Feature Selection via Statistical Testing**:
   - Performed **ANOVA (Analysis of Variance) tests** (`f_oneway`) to measure the statistical relationship between categorical features and `price`.
   - Features like `mainroad`, `guestroom`, `basement`, `airconditioning`, `prefarea`, and `furnishingstatus` showed highly significant p-values ($p < 0.05$).
   - `hotwaterheating` did not show statistical significance and was subsequently **dropped** from feature selection.
3. **Categorical Variable Encoding**:
   - Encoded non-numeric variables using **One-Hot Encoding** (`OneHotEncoder(drop='first')`) to fit numerical ML algorithms.
4. **Data Splitting**:
   - Segmented the dataset into an **80% training set** and a **20% testing set** to gauge final generalization.

---

## 🤖 Model Performance & Evaluation

Two models were trained and compared based on **Mean Squared Error (MSE)**, **Root Mean Squared Error (RMSE)**, and **$R^2$ Score**:

| Metric | 📈 Linear Regression (Best Model) | 🌳 Random Forest Regressor |
| :--- | :---: | :---: |
| **Mean Squared Error (MSE)** | $1.136 \times 10^{12}$ | $1.216 \times 10^{12}$ |
| **Root Mean Squared Error (RMSE)** | $1,066,220.53$ | $1,102,940.89$ |
| **R² Score** | **0.6717** | **0.6487** |

*Note: The **Linear Regression** model yielded a higher $R^2$ score and lower error metrics compared to the Random Forest Regressor on the test set.*

---

## 📈 Visualizations

The generated plots are saved in the `charts/` directory:
- **`price_histogram.png`**: Displays the distribution of home pricing, showing a cleaner shape after outlier removal.
- **`heatmap_corelation.png`**: Displays correlation strengths showing how features like `area` and `bathrooms` align strongly with pricing.
- **`predicted_vs_actual_price.png`**: A scatter plot representing the actual prices vs. predicted prices using the Linear Regression model.

---

## 💡 Key Insights & Recommendations

- **Top Features**: The features that influence housing prices the most are **`area`**, **`bathrooms`**, and **`airconditioning`**.
- **Insignificant Features**: Hot water heating (`hotwaterheating`) did not significantly correlate with price changes in this dataset.
- **Business Action**: For real estate developers or valuation models, **maximizing total area** and adding **bathroom counts** and **air conditioning units** adds the most measurable value to properties.

---

## 🚀 How to Run

1. Clone this repository.
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn scipy
   ```
3. Open and run the notebook `Notebook/House_Price_Prediction.ipynb` using Jupyter Notebook, JupyterLab, or VS Code.