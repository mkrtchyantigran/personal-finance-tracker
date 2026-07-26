# Personal Finance Tracker

A command-line tool for tracking income and expenses in a CSV file.

## Status

Work in progress.

- [x] Create the CSV file and append entries (`CSV.initialize_csv`, `CSV.add_entry`)
- [ ] User input for new entries (`data_entry.py`)
- [ ] Filter transactions by date range
- [ ] Summary of income, expenses, and net savings
- [ ] Plot transactions over time

## Requirements

- Python 3
- pandas

```
pip install pandas
```

## Usage

```
python main.py
```

Transactions are stored in `finance_data.csv`, which is created automatically on
first run. That file is not tracked in git.
