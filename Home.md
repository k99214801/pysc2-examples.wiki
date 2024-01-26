
```
select pw.user_id from prepaid_card_wallet_records pw
inner join users u on u.id = pw.user_id and u.status in (2,3) and u.system_version = 1
inner join prepaid_card_payments pp 
  on pp.prepaid_card_wallet_record_id = pw.id 
  and payment_type in ('PURCHASE_OF_GOODS', 'ATM_WITHDRAWAL') 
  and pp.created_at > '2024-01-25 15:00:00' 
  and pp.created_at <= '2024-01-26 04:00:00'
group by pw.user_id
```

