```
select
        i1_0.id,
        u1_0.name,
        u1_0.status,
        i2_0.encrypted_family_name,
        i2_0.encrypted_family_name_iv,
        i2_0.encrypted_given_name,
        i2_0.encrypted_given_name_iv,
        i1_0.updated_at,
        a1_0.email 
    from
        users u1_0 
    left join
        id_verify_records i1_0 
            on u1_0.id=i1_0.user_id 
    left join
        identifications i2_0 
            on u1_0.id=i2_0.user_id 
    left join
        admins a1_0 
            on a1_0.id=i1_0.admin_id 
    order by
        i1_0.id desc limit ?,
        ?

- 쿼리 dsl
jpaQueryFactory
                .select(
                    Projections.constructor(
                        GetManualIdVerifyHistoriesResponse::class.java,
                        idVerifyRecord.id,
                        user.name,
                        user.status,
                        identification.encryptedFamilyName,
                        identification.encryptedFamilyNameIv,
                        identification.encryptedGivenName,
                        identification.encryptedGivenNameIv,
                        idVerifyRecord.updatedAt,
                        admin.email
                    ),
                )
                .from(user)
                .leftJoin(idVerifyRecord).on(user.id.eq((idVerifyRecord.userId)))
                .leftJoin(identification).on(user.id.eq(identification.userId))
                .leftJoin(admin).on(admin.id.eq(idVerifyRecord.adminId))
                .orderBy(idVerifyRecord.id.desc())
```