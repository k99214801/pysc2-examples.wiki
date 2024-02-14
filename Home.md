```
select 
  u.id, 
  u.name, 
  u.status, 
  id.encrypted_family_name,
  id.encrypted_family_name_iv,
  id.encrypted_given_name,
  id.encrypted_given_name_iv,
  vr.updated_at,
  ad.email
from id_verify_records vr
inner join users u on u.id = vr.user_id
inner join identifications id on id.user_id = vr.user_id
left join admins ad on ad.id = vr.admin_id
order by vr.id desc limit 20
```