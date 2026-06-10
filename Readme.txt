# Chart Scheduler CLI (Jupyter Version)

A simple Python project to **automatically generate charts from a CSV file on a schedule**.  
Supports scheduling every few minutes, hours, or days.  

## 🚀 Features
- Read data from **any CSV file** (user input).
- Generate and save multiple charts:
  - Line Plot
  - Bar Plot
  - Histogram
  - Scatter Plot
- Save all charts automatically in the `output_charts/` folder.
- Flexible scheduling:
  - Every **N minutes**
  - Every **N hours**
  - Every **N days**
- Runs smoothly inside **Jupyter Notebook** (interactive inputs instead of CLI args).

---

## 🛠️ Installation

1. Clone this repo or copy the script to your system.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
