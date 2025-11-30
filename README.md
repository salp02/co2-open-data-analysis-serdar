# Global CO₂ Emissions Analysis Using Open Data
### **Author:** Serdar Alp Küçükoğlu  
### **Course:** Programming Project – Utilization of Open Data  
### **Date:** 19 November 2025  

---

## 📌 Project Overview
This project analyzes global CO₂ emissions using **open data** from *Our World in Data (OWID)*.  
The goal is to load, process, filter, and visualize CO₂ emission trends for selected countries using Python in Google Colab.

The analysis focuses on:
- Lithuania  
- Turkey  
- Germany  
- World (global aggregate)

---

## 🌍 Open Dataset Used

**Our World in Data – CO₂ and Greenhouse Gas Emissions Dataset**

- GitHub Repository: https://github.com/owid/co2-data  
- Direct CSV file used in the project:  
  https://raw.githubusercontent.com/owid/co2-data/master/owid-co2-data.csv  

This dataset contains:
- CO₂ emissions  
- CO₂ per capita  
- Population  
- GDP  
- Many related climate indicators  

It is open-access and frequently updated.

---

## 🚀 Features of the Project

### ✔ Data Loading  
Python automatically downloads the dataset from OWID GitHub.

### ✔ Data Processing  
- Country filtering  
- Year filtering (starting from 1960)  
- Data cleaning and selection  
- Generation of summary statistics  

### ✔ Visualizations  
The program automatically generates the following charts:

- `plot_total_co2.png`  
- `plot_co2_per_capita.png`  
- `plot_turkey_vs_world.png`  

### ✔ Clean Structure  
- Modular Python functions  
- PEP8-compliant coding  
- Organized code in a Colab notebook  
- Clear workflow using a `main()` function  

---

## 📁 Project Structure

/co2-open-data-analysis-serdar
│
├── co2_open_data_project.ipynb # Main analysis notebook
├── plot_total_co2.png # CO₂ by country
├── plot_co2_per_capita.png # CO₂ per capita
├── plot_turkey_vs_world.png # Turkey vs Global trend
└── README.md # Project documentation

yaml
Kodu kopyala

---

## ▶️ How to Run the Project

### **Option 1 — Google Colab**
1. Open Colab: https://colab.research.google.com  
2. Upload `co2_open_data_project.ipynb`  
3. Click **Runtime → Run all**  

### **Option 2 — Local Machine**
```bash
pip install pandas matplotlib
python3 main.py
📄 Report
A full PDF report is included separately.
It contains:

Project description

System architecture

Workflow diagram

Screenshots of results

Full source code (Appendix)

✨ Author
Serdar Alp Küçükoğlu, 2025
For educational and academic purposes.
