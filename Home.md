
```
select user_id, wallet_id, partner_user_id, system_version, name from prepaid_members
join users on users.id = prepaid_members.user_id and users.system_version not in (1, 2) and users.id >= 1 and users.id <= 100000
order by user_id;
```

