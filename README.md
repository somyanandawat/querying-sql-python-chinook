# Querying with SQL & Python

## Project Overview

This project explores the Chinook music store database using SQL and Python. The goal is to answer real-world business questions by querying structured data, analysing results, and creating visualizations.

The Chinook database represents a digital music store containing information about customers, employees, invoices, tracks, albums, and sales.

## Technologies Used

- Python
- SQLite
- SQL
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Objectives

1. Connect Python to a SQLite database using the `sqlite3` library.
2. Explore database tables, columns, and relationships.
3. Write SQL queries using SELECT, JOIN, GROUP BY, ORDER BY, and aggregate functions.
4. Load SQL query results into Pandas DataFrames.
5. Visualize business findings using Matplotlib.

## Business Questions and Findings

### 1. Which Are the 10 Best-Selling Tracks?

Used SQL JOIN and SUM operations to calculate the total quantity sold for each track.

**Finding:** The highest sales quantity was 2 units. A total of 256 tracks were tied at this maximum. Ten tracks were selected alphabetically from these tied tracks.

### 2. Which Country Generates the Most Revenue?

Grouped invoice revenue by billing country using SQL aggregation.

**Finding:** USA generated the highest revenue of $523.06.

### 3. Who Is the Top-Performing Sales Employee?

Connected the Employee, Customer, and Invoice tables to calculate revenue attributed to each employee's assigned customers.

**Finding:** Jane Peacock ranked first with attributed revenue of $833.04.

## Data Visualization

Created three bar charts using Matplotlib:

- Top 10 Best-Selling Tracks
- Top 10 Countries by Revenue
- Sales Performance by Employee

## Database Information

**Dataset:** Chinook SQLite Database

**Source:** https://github.com/lerocha/chinook-database

To run the notebook, download `Chinook_Sqlite.sqlite` and place it in the same directory as the Jupyter Notebook.

## Project Structure

```text
querying-sql-python-chinook/
│
├── Chinook_SQL_Python_Project.ipynb
├── Chinook_Sqlite.sqlite
└── README.md
```

## Key Learning Outcomes

- Understanding relational databases.
- Working with primary keys and foreign keys.
- Writing SQL queries using JOIN and GROUP BY.
- Connecting SQLite with Python.
- Analysing data using Pandas.
- Creating business visualizations using Matplotlib.

## Roadmap.sh Project

Project Link: https://roadmap.sh/projects/querying-sql-python

## Author

**Somya Nandawat**

GitHub: https://github.com/somyanandawat
