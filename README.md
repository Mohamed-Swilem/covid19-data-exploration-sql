# COVID Data Exploration in SQL Server

Exploratory T-SQL queries using aggregations, joins, CTEs, window functions, a temporary table, and a view over deaths and vaccination tables.

[Read the original SQL](COVID%20Portfolio%20Project.sql) · [Detailed review notes](https://github.com/Mohamed-Swilem/data-analytics-portfolio/tree/main/projects/covid-sql-exploration)

## Scope and limitations

- The source data files and their dates are not present. Queries were reviewed statically, not executed.
- Use decimal arithmetic and a protected denominator before interpreting percentages; integer division and zero denominators are possible.
- The running sum is vaccination doses, not unique people vaccinated.
- MAX(country deaths) grouped by continent is the maximum country total, not total deaths for the continent.
- The view-creation statement needs its own SQL Server batch, and source column types should be checked for overflow.
- This is a historical SQL exercise; it does not provide current health statistics or personal medical risk.

No source database or reproducible execution results are included.
