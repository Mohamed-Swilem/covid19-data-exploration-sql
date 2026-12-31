# COVID-19 Data Exploration in SQL

![COVID-19 Data Exploration in SQL - project cover](images/project-cover.svg)

**SQL Server · T-SQL · Learning project**

Exploratory T-SQL queries using aggregations, joins, CTEs, window functions, a temporary table, and a view over deaths and vaccination tables.

[Back to portfolio](https://github.com/Mohamed-Swilem/data-analytics-portfolio) · [Original repository](https://github.com/Mohamed-Swilem/covid19-data-exploration-sql) · [Read SQL](COVID%20Portfolio%20Project.sql)

## Review notes

- The source data files and their dates are not present. Queries were reviewed statically, not executed.
- Use decimal arithmetic and a protected denominator before interpreting percentages; integer division and zero denominators are possible.
- The running sum is vaccination doses, not unique people vaccinated.
- MAX(country deaths) grouped by continent is the maximum country total, not total deaths for the continent.
- The view-creation statement needs its own SQL Server batch, and source column types should be checked for overflow.
- This is a historical SQL exercise; it does not provide current health statistics or personal medical risk.

## Reproduction

The original data is not supplied. Create the expected tables in a local SQL Server sandbox before attempting any query. Review and run statements individually. No results or affected-row counts are asserted. The original script is preserved as an inspectable learning artifact.

## Project structure

![Project structure](images/project-structure.svg)

Workflow diagram of the original SQL; source databases are not bundled.
