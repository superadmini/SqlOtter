# How to export PostgreSQL query results to CSV with headers

In SqlOtter, run the query, open **Export Query Results** from the SQL Editor results, choose **CSV**, and leave **Include field names in first row** checked. The export uses rows the editor fetched, including rows hidden by a local display filter. If your query has a limit or your editor fetched only part of the result, the file reflects that scope.

## Start with a small read-only query

Use this example to check the header and row count before exporting real data. It uses synthetic rows and needs no tables.

```sql
SELECT order_id, status
FROM (VALUES (101, 'paid'), (102, 'pending'), (103, 'paid'))
  AS sample(order_id, status)
WHERE status = 'paid'
ORDER BY order_id;
```

1. Run the query and confirm the result shows orders 101 and 103.
2. Open **Export Query Results**. For one rectangular CSV, run the export query by itself in a fresh editor tab. If several result sets are present, the SQL Editor export can put them in the same file, separated by blank lines, with a header for each result set.
3. Choose **CSV**, leave **Include field names in first row** checked, and select the comma delimiter. Click **Browse...** next to **Export Path** to select the output directory, then choose a new **Filename**. An existing file at that path can be overwritten. Click **Export**.
4. Open the file in a text editor. It should contain two data records beneath the header.

```csv
order_id,status
101,paid
103,paid
```

For a real report, put the required row conditions in the SQL so you can reproduce the export. Check the query limit and the number of fetched rows before sharing the file. When a CSV can have quoted multiline fields, count records with a CSV reader because one record can span several lines.

[PostgreSQL SELECT reference](https://www.postgresql.org/docs/current/sql-select.html)
