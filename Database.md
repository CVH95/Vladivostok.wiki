# 1. MES Database

Log into MySQL with _rsd_ user credentials. 

```sh
$ mysql -u rsd -p
```

Then:


```sql
mysql> use rsd2018
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+-------------------+
| Tables_in_rsd2018 |
+-------------------+
| jobs              |
| log               |
+-------------------+
2 rows in set (0.00 sec)

mysql> select * from jobs;
+----+---------------------+-----+------+--------+--------+--------+
| id | time                | red | blue | yellow | status | ticket |
+----+---------------------+-----+------+--------+--------+--------+
|  1 | 2018-10-22 01:10:38 |   1 |    2 |      0 |      2 | 777BCB |
|  2 | 2018-11-12 08:50:32 |   2 |    3 |      0 |      1 | NULL   |
|  3 | 2018-11-12 08:50:38 |   2 |    3 |      0 |      1 | NULL   |
|  4 | 2018-11-12 08:50:43 |   1 |    0 |      0 |      1 | NULL   |
|  5 | 2018-11-12 08:50:48 |   1 |    3 |      0 |      1 | NULL   |
+----+---------------------+-----+------+--------+--------+--------+
5 rows in set (0.00 sec)

mysql> select * from log;
+----+---------------------+---------+---------------------+-------+
| id | time                | cell_id | comment             | event |
+----+---------------------+---------+---------------------+-------+
|  1 | 2018-10-22 01:12:59 |       1 | NULL                |     0 |
|  2 | 2018-10-22 02:14:02 |       2 | more to come        |     2 |
|  6 | 2018-10-28 23:38:43 |       2 | Hej                 |     3 |
| 10 | 2018-10-29 00:03:54 |       2 | Hej                 |     3 |
| 12 | 2018-10-29 00:23:25 |       2 | curl entry          |     3 |
| 13 | 2018-10-29 01:25:31 |       2 | curl entry          |     2 |
| 14 | 2018-10-29 01:33:58 |       2 | curl entry          |     2 |
| 15 | 2018-10-29 01:34:01 |       2 | curl entry          |     2 |
| 16 | 2018-10-29 01:34:40 |       2 | curl entry          |     2 |
| 17 | 2018-10-29 01:34:41 |       2 | curl entry          |     2 |
| 18 | 2018-10-29 01:34:46 |       2 | curl entry          |     2 |
| 19 | 2018-10-29 01:34:48 |       2 | curl entry          |     2 |
| 20 | 2018-10-29 01:34:49 |       2 | curl entry          |     2 |
| 21 | 2018-11-09 11:13:16 |       3 | Carlos              |     0 |
| 22 | 2018-11-09 16:55:41 |       3 | Carlos tries 2.0    |     4 |
| 23 | 2018-11-09 17:03:23 |       3 | Carlos goes for 3.0 |     7 |
| 24 | 2018-11-09 17:07:28 |       3 | Carlos logs 4.0     |     3 |
| 25 | 2018-11-10 12:17:02 |       3 | Today is Sabbat     |     0 |
+----+---------------------+---------+---------------------+-------+
18 rows in set (0.00 sec)
```