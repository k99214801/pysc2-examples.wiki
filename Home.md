
```
select d.receiver_address
from
(
select row_number() over(order by u.created_at desc) as row_num,
email as receiver_address
from users as u
where u.email != ""
) as d
where row_num between 1 and 400000
```

