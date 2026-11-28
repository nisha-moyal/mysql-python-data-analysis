# MySQL Python Data Analysis

An end-to-end data analysis workflow demonstrating how to deploy a MySQL database inside Google Colab, import a `.sql` dump, and query records into Python using SQLAlchemy, PyMySQL, and Pandas.

## Tech Stack
* **Database:** MySQL Server
* **Python Libraries:** `SQLAlchemy`, `PyMySQL`, `Pandas`
* **Environment:** Google Colab / Jupyter Notebook

## How to Run This Notebook
1. **Open in Google Colab:** Click on the `.ipynb` notebook file in this repository and select **Open in Colab**.
2. **Upload the SQL Dump:** Open the **Files** sidebar in Colab and upload your `.sql` database dump file (e.g., `sakila.sql`).
3. **Install & Start MySQL:** Run the setup cells at the top of the notebook to install `mysql-server` on the Colab virtual machine, start the background service, and configure a local MySQL user.
4. **Import & Query:** Run the database import commands to load your tables into MySQL, then execute the SQLAlchemy and Pandas cells to analyze the data.

## Project Structure
* `mysql_python_analysis.ipynb` — Main notebook containing the MySQL server setup, SQLAlchemy engine configuration, and SQL queries.
* `README.md` — Project overview and setup instructions.
