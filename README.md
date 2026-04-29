# Aviation Data Analysis: Flight Performance & Delay Trends

## 📌 Project Overview
This project involves a comprehensive analysis of over 98,000 flight records to identify the primary causes of delays and cancellations. The goal is to provide data-driven insights to improve airline operational efficiency and customer satisfaction.

## 📊 Key Findings
- **High Disruption Rate:** 66.7% of total flights were either delayed or cancelled.
- **Top Hubs:** San Pedro and Santa Maria airports were identified as high-traffic congestion points.
- **Seasonal Consistency:** Delay patterns remained relatively constant throughout the year, suggesting systemic logistical issues rather than seasonal weather impact.

## 🛠 Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Google Colab / Jupyter Notebook

- ### 🛠 Sample Code (Data Visualization)
```python
# Flight Status Distribution
plt.figure(figsize=(8,8))
df['Flight Status'].value_counts().plot(kind='pie', autopct='%1.1f%%')
plt.title('Flight Status Overview')
plt.show()

## 📂 Project Structure
- `Airline_Dataset_Analysis.ipynb`: The main Python notebook containing code for cleaning and visualization.
- `Aviation_Data_Analysis_Report.pdf`: A professional executive summary of the project.
- `Dataset/`: Contains the raw flight data used for analysis.

## 🚀 How to Run
1. Clone the repository: `git clone https://github.com/your-username/Aviation-Data-Analysis-Flight-Delays.git`
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Run the Jupyter notebook to see the analysis in action.

## 👤 Author
**Himasha Edirisinghe**
*Data Science Student at Sri Lanka Technology Campus*
