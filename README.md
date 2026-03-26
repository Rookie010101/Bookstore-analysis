# 📚 Bookstore Inventory Management & Sales Analysis

A Python-based command-line application for managing bookstore inventory, recording sales, generating store reports, and visualizing performance data through an interactive dashboard.

---

## 📁 Project Structure

```
bookstore/
├── README.md                  # Project documentation
├── Bookstore_analysis.py      # Main application script
├── inventory.csv              # Inventory dataset
├── sales.csv                  # Sales transactions dataset
└── visualisation.png          # Sample dashboard output
```

---

## ⚙️ Requirements

- Python 3.10+ (required for `match` statement support)

Install all dependencies with:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## 🚀 Getting Started

1. Place `inventory.csv` and `sales.csv` in the **same directory** as `Bookstore_analysis.py`.
2. Run the application:

```bash
python Bookstore_analysis.py
```

3. Use the numbered menu to manage inventory, record sales, or generate reports.

---

## 📊 Datasets

### `inventory.csv`

| Column     | Type    | Description             | Example              |
|------------|---------|-------------------------|----------------------|
| `Title`    | String  | Book title              | The Alchemist        |
| `Author`   | String  | Author's full name      | Paulo Coelho         |
| `Genre`    | String  | Book genre/category     | Fiction              |
| `Price`    | Integer | Retail price            | 299                  |
| `Quantity` | Integer | Current stock count     | 12                   |

**Sample genres:** Fiction, Self-help, Classic, Dystopian, Fantasy, History, Finance

### `sales.csv`

| Column           | Type    | Description                     | Example       |
|------------------|---------|---------------------------------|---------------|
| `Date`           | Date    | Transaction date (YYYY-MM-DD)   | 2024-01-03    |
| `Title`          | String  | Title of the book sold          | Atomic Habits |
| `Quantity Sold`  | Integer | Number of units sold            | 5             |
| `Total Revenue`  | Float   | Revenue = Quantity Sold × Price | 84.95         |

> **Note:** Column names with spaces (e.g. `Quantity Sold`) are automatically normalized to underscores (`Quantity_Sold`) when loaded by the application.

---

## 🖥️ Application Menu

```
------------------------------
  INVENTORY MANAGEMENT SYSTEM
------------------------------
1. Add a New Book
2. Update Inventory (Add Stock)
3. Record a Sale
4. Generate Store Report
5. Visualisation
6. Save and Exit
```

### Option 1 — Add a New Book
Adds a new book to inventory. If the title already exists, its stock is increased instead of creating a duplicate.

```
Enter Book Title: Atomic Habits
Enter Author: James Clear
Enter Genre: Self-help
Enter Price: $499
Enter Initial Quantity: 10
-> Added new book: 'Atomic Habits' by James Clear.
```

### Option 2 — Update Inventory
Adds more copies to an existing book's stock.

```
Enter Book Title to update: The Alchemist
Enter number of books to add to stock: 5
-> Stock updated successfully for 'The Alchemist'.
```

### Option 3 — Record a Sale
Deducts stock and logs the sale with today's date and auto-calculated revenue. Blocks the sale if stock is insufficient.

```
Enter Book Title sold: Rich Dad Poor Dad
Enter number of copies sold: 2
-> Sold 2 copies of 'Rich Dad Poor Dad' for $798.00.
```

### Option 4 — Generate Store Report
Prints a full summary report to the terminal including top 5 best-sellers.

```
========================================
          BOOKSTORE REPORT
========================================
Total Unique Books:      10
Total Stock Available:   95
Total Units Sold:        142
Total Revenue Generated: $58243.50

--- Top Best-Selling Books ---
Atomic Habits            45
The Alchemist            38
Ikigai                   21
Harry Potter...          18
1984                     12
========================================
```

### Option 5 — Visualisation
Generates a **2×2 performance dashboard** and displays it as a popup window. See the [Dashboard Preview](#-dashboard-preview) below.

### Option 6 — Save and Exit
Persists all in-memory changes back to `inventory.csv` and `sales.csv`, then exits cleanly.

---

## 📈 Dashboard Preview

Running **Option 5** generates the following visual dashboard:

![Bookstore Performance Dashboard](visualisation.png)

The dashboard contains four plots:

| Plot | Type | Description |
|------|------|-------------|
| **Top-left** | Bar Chart | Total unit sales per genre |
| **Top-right** | Line Graph | Daily revenue trends over time |
| **Bottom-left** | Pie Chart | Revenue share (%) by genre |
| **Bottom-right** | Heatmap | Correlation between book price and sales volume |

**Key insights from the sample dashboard:**
- `Self-help` leads in total units sold (~52 units)
- `Fiction` dominates revenue share at **20.1%**, followed by `Self-help` at **35.3%**
- Daily revenue fluctuates between ~$25–$165, peaking around April–May 2024
- Price vs. Sales Volume shows a moderate positive correlation of **0.50**

---

## 🏗️ Code Structure

### `Bookstore` Class

| Method | Description |
|--------|-------------|
| `__init__()` | Loads `inventory.csv` and `sales.csv` on startup |
| `load_data()` | Reads CSV safely; auto-normalizes column names (spaces → underscores) |
| `save_data()` | Writes updated DataFrames back to CSV files |
| `add_book()` | Adds a new book or increments stock if title already exists |
| `update_inventory()` | Adds stock quantity to an existing book |
| `record_sale()` | Validates stock, deducts quantity, logs sale with timestamp |
| `generate_report()` | Prints summary stats and top 5 best-sellers to terminal |
| `visualize_data()` | Renders a 2×2 matplotlib/seaborn dashboard |

### `main_menu()` Function
Drives the CLI loop using Python 3.10+ `match` statement. Defined as a static-style method inside the class and called via `Bookstore.main_menu()` at entry point.

---

## 📋 Data Quality Notes

- Prices in `inventory.csv` are integers (e.g. `299`, `499`).
- Revenue in `sales.csv` is stored as float (e.g. `84.95`).
- All dates use ISO 8601 format (`YYYY-MM-DD`) for reliable `pd.to_datetime()` parsing.
- Column name normalization is handled automatically on load — no manual preprocessing needed.
- All data changes are **in-memory** until **Option 6** is selected.

---

## 📌 Notes

- Selling more copies than available stock is blocked with a descriptive error message.
- New sales are auto-timestamped with the current system date.
- The visualisation window must be **closed** before returning to the menu.
- Unsaved changes are lost if the program is exited without selecting Option 6.

---

*Bookstore Inventory Management & Sales Analysis — Python Project*
