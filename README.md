# personal_finance_assistant
#  Personal Finance Assistant

An AI-powered personal finance tool that turns a raw bank statement into a categorized transaction table, an interactive spending chart, and a plain-English budget report with savings tips. Built with **Google Gemini**, **Gradio**, **Pandas**, and **Plotly**, and designed to run in Google Colab.

##  Features

- **Flexible input**: upload a PDF, CSV, or TXT bank statement, or paste transactions directly.
- **Structured extraction**: Gemini converts messy statement text into clean JSON using a strict Pydantic schema (date, description, amount, type, category).
- **Auto-categorization**: transactions are labeled as income or expense and grouped into categories such as Food, Rent, Utilities, Shopping, Transport, Salary, and Entertainment.
- **Budget analytics via tool calling**: Gemini calls two Python functions to compute figures instead of guessing:
  - `calculate_budget_summary`: total income, total expenses, net savings, savings rate, and per-category totals.
  - `analyze_spending_trends`: top spending category, largest single expense, and average expense size.
- **Interactive dashboard** with four tabs:
  -  Budget & Savings Report
  - Spending Chart (Plotly donut chart)
  -  Categorized Transactions (table)
  - `{ }` Raw JSON output
- **One-click sample data** to try the app instantly.
- **Shareable link**: Gradio generates a temporary public URL when launched.

## Tech Stack

| Purpose | Library |
|---|---|
| LLM and structured output | `google-genai` (Gemini) |
| Schema validation | `pydantic` |
| Web UI | `gradio` |
| Data handling | `pandas` |
| Charts | `plotly` |
| PDF text extraction | `pypdf` |

##  Getting Started

### 1. Open the notebook
Upload `personal_finance_assistance.ipynb` to [Google Colab](https://colab.research.google.com/) (or open it from GitHub).

### 2. Add your Gemini API key
1. Get a free key from [Google AI Studio](https://aistudio.google.com/apikey).
2. In Colab, click the  **Secrets** icon in the left sidebar.
3. Add a secret named `GEMINI_API_KEY`, paste your key, and enable notebook access.

### 3. Run the cells
Run all cells in order. The last UI cell launches the app and prints a public Gradio link.

### 4. Try it out
- Click **Load Sample Data**, then **Analyze Finances**, or
- Upload your own statement (`.pdf`, `.csv`, `.txt`).

The notebook also includes a cell that generates a synthetic CSV statement (`synthetic_statement_75.csv`) you can upload for testing.

## How It Works

```
Upload / Paste  →  Text extraction (pypdf / file read)
                →  Gemini + Pydantic schema  →  Structured JSON transactions
                →  Pandas DataFrame  →  Plotly chart + table
                →  Gemini + Python tools  →  Budget report and savings tips
```

## Project Structure

```
.
├── personal_finance_assistance.ipynb   # Full app: extraction, tools, UI
└── README.md
```

##  Notes and Limitations

- Categorization and extraction are done by an LLM, so always double-check results against your original statement.
- Financial data is sent to the Gemini API. Avoid uploading statements with sensitive account numbers; redact them first.
- The Gradio share link is temporary (about one week) and publicly accessible while it is active.
- This tool provides general insights only and is **not professional financial advice**.
- Never commit your API key to GitHub. Use Colab Secrets or environment variables.

## Possible Improvements

- Month-over-month trend charts and budget goals
- Export reports to PDF or Excel
- Support for multiple currencies
- Recurring-subscription detection

## 👤 Author

**Misbah Imran**
GitHub: [@misbahimrandhoria2010-cyber](https://github.com/misbahimrandhoria2010-cyber)
