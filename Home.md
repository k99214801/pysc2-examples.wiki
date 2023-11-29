```
select user_id, fcm_token  from user_device_tokens 
where user_id in (select user_id from user_migrations where is_migrated  = 1 and created_at>='2023-11-16') and version =1

```