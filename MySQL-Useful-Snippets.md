### Illuminating Duplicates
* Suppose you have a table as below

| ColOne | ColTwo | ColumnWithDuplicatedValues |
| ------------- | ------------- | ------------- |
| a | 1 | alpha  |
| b  | 2 | beta |
| c  | 3 | alpha |
| d  | 4 | gamma |
| e  | 5 | delta |
| f  | 6 | beta |
| g  | 7 | beta |
* Run this query
```
SELECT *
FROM table
INNER JOIN (
    SELECT columnwithduplicatedvalues
    FROM table
    GROUP BY columnwithduplicatedvalues HAVING COUNT(*) > 1
    ) dup
ON table.columnwithduplicatedvalues = dup.columnwithduplicatedvalues
ORDER BY table.columnwithduplicatedvalues
;
* The inner Query would return a Column of Values that are duplicated (but only quantity = 1 for each item)
* The outer Query Joins with this list of duplicated values , thereby removing non-duplicated values , and re-orders itself
```