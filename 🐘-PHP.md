# 🐘 PHP

In this page you find information about PHP code.

## 🔗 Database connection

### Changing info about database

When you need to change data to access database, you can change `DatabaseConfig.php` (php -> db).

### Make query

To make query you should:
1. Create instance of `DatabaseConn` (php -> db).
2. Now, you have access to public method `query([string], [bool])`. In 1st parameter you type your statement, as 2nd parameter you type bool (You want records from database `true`, or you don't want it `false`).
3. Method returns void or array (rows from database).

