### Implementing Pagination

source: https://mysql.rjweb.org/doc.php/pagination

- article goes over multiple attempts to arrive at the following solution

INDEX(topic, is_deleted, id)

```SQL
SELECT  *
    FROM  items
    WHERE topic = 'xyz'
      AND id > 876
      AND is_deleted = 0
    ORDER BY id ASC
    LIMIT 11
```

Note

- avoid OFFSET (slow for later pages)
- id is similar to datetime but guaranteed to be unique
- instead of deleting entries, have a is_deleted flag
- when getting 10 pages at a time, instead get 11 so you know you can have a "next page" button
- you can use `LIMIT 41 OFFSET 10` to get the next 4 pages in advance