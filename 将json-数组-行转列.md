```sql
lateral view explode(
        split(
            regexp_replace(
                regexp_extract(capacityFilterList, '^\\[(.+)\\]$', 1),
                '\\}\\,\\{',
                '\\}\\|\\|\\{'
            ),
            '\\|\\|'
        )
    ) ainfo as capacityFilter;
```