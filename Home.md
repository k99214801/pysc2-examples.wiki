```
select
        user0_.id as col_0_0_,
        card1_.id as col_1_0_,
        user0_.name as col_2_0_,
        user0_.user_ci as col_3_0_,
        identifica3_.gender as col_4_0_,
        user0_.date_of_birth as col_5_0_,
        user0_.encrypted_phone as col_6_0_,
        identifica3_.encrypted_family_name as col_7_0_,
        identifica3_.encrypted_family_name_iv as col_8_0_,
        identifica3_.encrypted_given_name as col_9_0_,
        identifica3_.encrypted_given_name_iv as col_10_0_,
        card1_.issuance_type as col_11_0_,
        cardsecuri4_.encrypted_password as col_12_0_,
        user0_.is_foreigner as col_13_0_,
        bankaccoun5_.fintech_num as col_14_0_,
        user0_.fintech_num as col_15_0_,
        user0_.created_at as col_16_0_,
        user0_.status as col_17_0_,
        cardsecuri4_.encrypted_cvc as col_18_0_,
        card1_.status as col_19_0_,
        card1_.card_retry_count as col_20_0_,
        cardsecuri4_.encrypted_year_month as col_21_0_ 
    from
        users user0_ 
    inner join
        prepaid_cards card1_ 
            on (
                card1_.user_id=user0_.id
            ) 
    left outer join
        prepaid_members member2_ 
            on (
                member2_.user_id=user0_.id
            ) 
    left outer join
        identifications identifica3_ 
            on (
                identifica3_.user_id=user0_.id
            ) 
    left outer join
        prepaid_card_identifications cardsecuri4_ 
            on (
                cardsecuri4_.prepaid_card_id=card1_.id
            ) 
    left outer join
        bank_accounts bankaccoun5_ 
            on (
                bankaccoun5_.user_id=user0_.id 
                and bankaccoun5_.id=(
                    select
                        max(bankaccoun6_.id) 
                from
                    bank_accounts bankaccoun6_ 
                where
                    bankaccoun6_.user_id=user0_.id
            )
        ) 
    where
        user0_.system_version=1 
        and card1_.id>1
        and card1_.id<=?
    order by
        card1_.id asc limit 1000
```