# SQL Notes and Assignments

My SQL (MySQL) learning notes and practice assignments.

## Contents

| File | Topic |
| --- | --- |
| `Introduction.txt` | Data, information, FMS vs DBMS, RDBMS basics |
| `Data.txt` | Extended database fundamentals notes |
| `DDL Commands.txt` | `CREATE`, `ALTER`, `DROP`, constraints |
| `DML_DQL.txt` | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| `Operators.txt` | Arithmetic, relational, logical, `LIKE`, `IN`, `BETWEEN` |
| `NumericFunctions AND string opt in sql.txt` | Numeric and string functions |
| `aggregate function.txt` | `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING` |
| `JOINS.txt` | Inner, left, right, self and cross joins |
| `SubQueiers.txt` | Subqueries |
| `TCL and logs.txt` | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |
| `assigment 1.txt` | Assignment 1: operator queries on an `employees` table |
| `Assigment 2.txt` | Assignment 2: MySQL session with answers |

## Try the queries

Run MySQL 8 locally (for example with Docker) and paste the queries into the client:

```bash
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root -p 127.0.0.1:3306:3306 mysql:8.0
docker exec -it mysql mysql -uroot -proot
```
