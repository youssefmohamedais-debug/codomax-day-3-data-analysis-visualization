# Data Analysis & Visualization 📊

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?logo=plotly&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

An interactive **Google Colab notebook** that demonstrates the complete beginner
data-analysis workflow: loading a dataset, exploring it, cleaning it, analyzing
it, and visualizing it with charts.

---

## 🎯 Objectives

1. Learn how to work with datasets using **Pandas** and **NumPy**.
2. Load and explore a sample dataset.
3. Perform simple data cleaning and analysis.
4. Create **bar**, **line**, and **pie** charts using **Matplotlib**.

---

## 📂 Project Structure

| File | Description |
|---|---|
| `data_analysis_visualization_colab.ipynb` | The full interactive notebook |
| `README.md` | This file |

## 🧩 Notebook Workflow

| Step | What you do | Key tools |
|---|---|---|
| 1 | Import libraries | `numpy`, `pandas`, `matplotlib` |
| 2 | Create & load a sample dataset | `pd.DataFrame`, `to_csv`, `read_csv` |
| 3 | Explore the data | `head`, `info`, `describe`, `isnull` |
| 4 | Clean the data | `fillna`, `drop_duplicates` |
| 5 | Analyze the data | `groupby`, `np.sum`, `np.mean`, `np.std` |
| 6 | Visualize the data | Line chart, Bar chart, Pie chart |

---

## 📊 The Dataset

A sample **sales dataset** with two products (Laptop & Phone) over 6 months.
Missing values are intentionally included so you can practice data cleaning.

---

## 🚀 How to Run on Google Colab

1. Open [colab.research.google.com](https://colab.research.google.com)
2. Go to **File → Upload notebook** and select `data_analysis_visualization_colab.ipynb`
3. Run **Runtime → Run all**

## 💻 Run Locally (Optional)

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook data_analysis_visualization_colab.ipynb
```

---

## 📈 Sample Output

- **Line chart** — monthly sales per product
- **Bar chart** — total sales per product
- **Pie chart** — each product's share of total sales

---

## 🛠️ Requirements

- Python 3.10+
- `numpy`, `pandas`, `matplotlib`

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---
<div align="center">Made with ❤️ for educational purposes 🚀</div>
