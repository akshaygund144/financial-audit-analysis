# Internal Financial Audit Analysis

An automated internal audit system built in Python that analyses five financial datasets to detect anomalies, flag risks, and produce a consolidated audit report.

---

## 📌 Objective

Simulate a real-world internal audit across five financial modules — Accounts Receivable, Accounts Payable, General Ledger, Expense Claims, and Budget vs. Actuals — to surface risks that would typically require manual review.

---

## 📂 Project Structure

```
├── financial_audit_analysis.ipynb   # Main analysis notebook
├── accounts_receivable.xlsx         # Customer invoice data (500 records)
├── accounts_payable.xlsx            # Vendor bill data (600 records)
├── general_ledger.xlsx              # Journal entries (800 records)
├── expense_claims.xlsx              # Employee expense submissions (350 records)
├── budget_forecast.xlsx             # Departmental budget vs actuals (200 records)
├── requirements.txt
└── README.md
```

---

## 🔍 Audit Tests Performed

### 1. Accounts Receivable
- Overdue invoice detection (past due date with outstanding balance)
- Collection rate calculation
- Monthly outstanding trend

### 2. Accounts Payable
- Overdue payable detection
- **Overpayment detection** — bills where `Paid_Amount > Amount`
- Payment rate analysis

### 3. General Ledger
- **Double-entry balance check** — total debits must equal total credits
- Entry breakdown by transaction type
- Monthly debit vs. credit volume trend

### 4. Expense Claims
- Unapproved/rejected claims flagging
- **High-value claim detection** — claims above the 95th percentile
- Approval rate analysis

### 5. Budget vs. Actual
- Variance calculation per department per month
- Over-budget and under-budget department identification
- Variance visualisation

---

## 📊 Sample Findings

| Area | Key Flag |
|---|---|
| Accounts Receivable | Overdue invoices with outstanding balances |
| Accounts Payable | Overpaid vendor bills detected |
| General Ledger | ⚠️ Debit/Credit imbalance of ₹677,022 |
| Expense Claims | 740 unapproved claims flagged |
| Budget vs Actual | Multiple departments over budget |

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/financial-audit-analysis.git
cd financial-audit-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook financial_audit_analysis.ipynb
```

> ⚠️ All 5 Excel files must be in the same directory as the notebook.

---

## 🛠️ Tech Stack

- **Python 3.12**
- **Pandas** — data loading, cleaning, and audit logic
- **NumPy** — numerical operations
- **Matplotlib / Seaborn** — visualisations

---

## 🔮 Future Improvements

- Add multi-year trend analysis
- Build an interactive dashboard with Plotly/Dash
- Automate report export to PDF
- Integrate with live ERP/accounting APIs (SAP, QuickBooks)
