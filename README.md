# Week 4: Mini Project – Expense Tracker

## Overview
A beginner-friendly Python expense tracker that records daily expenses, displays all transactions, calculates category-wise spending, and saves records in a CSV file so they can be loaded again later.

## Features
- Add expenses with date, category, description, and amount
- View all recorded expenses
- Calculate total spending for each category
- Save and reload expense records using `expenses.csv`
- Generate a monthly summary with total spending, highest-spending category, and average spending per calendar day
- Visualize category spending using bar and pie charts
- Includes 15 sample expenses for December 2026

## Technologies Used
- Python 3
- Pandas
- Matplotlib
- CSV file handling
- Jupyter Notebook / Google Colab

## Project Files
| File | Description |
|---|---|
| `Week4_Expense_Tracker.ipynb` | Main Jupyter Notebook containing the project code and outputs |
| `expenses.csv` | Sample expense records saved in CSV format |
| `Week4_Expense_Tracker_Report.docx` | Project report with code, summary, and charts |

## Sample Monthly Results
**Month:** December 2026

| Metric | Result |
|---|---:|
| Number of expenses | 15 |
| Total spent | ₹4,403.00 |
| Highest-spending category | Shopping – ₹1,300.00 |
| Average per calendar day | ₹142.03 |

### Category-wise Spending
| Category | Total |
|---|---:|
| Shopping | ₹1,300 |
| Food | ₹1,250 |
| Bills | ₹798 |
| Transport | ₹480 |
| Entertainment | ₹300 |
| Health | ₹275 |

*Average per day is calculated by dividing the monthly total by 31 calendar days.*

## How to Run

### Option 1: Google Colab
1. Download `Week4_Expense_Tracker.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the notebook.
4. Select **Runtime → Run all**.
5. The notebook creates or updates `expenses.csv` in its working environment.

### Option 2: Run Locally
1. Install Python 3.
2. Install the required libraries:

   ```bash
   pip install pandas matplotlib notebook
   ```

3. Keep the notebook and `expenses.csv` in the same working folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Week4_Expense_Tracker.ipynb` and run the cells from top to bottom.

## CSV Data Format
The CSV file uses these columns:
- `date` – Expense date in `YYYY-MM-DD` format
- `category` – Expense category
- `description` – Short details about the expense
- `amount` – Expense amount in Indian rupees

The notebook demonstrates loading saved records and writing records back to the CSV file. In Google Colab, files in the temporary runtime may not remain available after the session ends; download the CSV or save it to Google Drive for long-term storage.

