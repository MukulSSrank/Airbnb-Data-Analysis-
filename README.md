# 🏡 Airbnb Data Analysis  
![Python](https://img.shields.io/badge/Python-3.9-blue)  
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-green)  
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange)  
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-yellow)  
![Status](https://img.shields.io/badge/Project-Completed-success)  

## 📖 Project Overview  
This project analyzes **Airbnb open data** to explore how pricing, neighborhoods, and room types impact the short-term rental market.  
Through **data cleaning, visualization, and trend analysis**, the project provides insights into:  

- 💰 **Pricing distribution** across listings  
- 🏘️ **Room type availability & demand**  
- 🌍 **Neighborhood dominance** (Manhattan, Brooklyn, etc.)  
- 📈 **Customer review patterns** over time  

This project highlights **data wrangling, EDA, and visualization skills** using **Python**.  

---

## 🛠️ Tech Stack  
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn  
- **Notebook:** Jupyter  

---

## 📂 Dataset  
- **Source:** Airbnb Open Dataset  
- **Size:** ~100K rows × 26 columns  
- **Features:** Listing ID, host info, room type, neighborhood, price, availability, reviews  

---

## 🔎 Analysis Workflow  
1️⃣ **Data Cleaning** 🧹  
- Converted data types  
- Removed duplicates & irrelevant columns  
- Handled missing values  

2️⃣ **Exploratory Data Analysis (EDA)** 🔍  
- Price distribution  
- Room type frequency  
- Neighborhood listing counts  
- Price comparison by room type  
- Reviews trend analysis  

3️⃣ **Visualization** 🎨  
- Histograms, bar charts, box plots, line graphs  

---

## 📊 Insights at a Glance  
✨ Majority of listings are **Entire home/apt** and **Private rooms**  
✨ **Manhattan & Brooklyn** dominate listings  
✨ Price variation is highest for **Hotel rooms** and **Entire homes**  
✨ Review activity shows **seasonal spikes**, indicating travel trends  

---

## 📸 Sample Visuals  
| Price Distribution | Room Type Distribution | Reviews Over Time |  
|--------------------|------------------------|-------------------|  
| ![Price](images/price_distribution.png) | ![Room](images/room_type_distribution.png) | ![Reviews](images/reviews_trend.png) |  

---

## 🚀 How to Run  
```bash
# Clone repository
git clone https://github.com/your-username/airbnb-data-analysis.git
cd airbnb-data-analysis

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook Airbnb_Analysis.ipynb
