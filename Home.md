```
body = {
      toWalletId: to_wallet_id,
      amount: amount,
      baseExchangeRate: std_rate,
      usdExchangeRate: usd_rate,
      fromAdditionalInfos: {
        encryptedToName: encrypted_to_name,
        encryptedToPhone: encrypted_to_phone,
        toUserId: to_user_id,
        toPartnerUserId: to_partner_user_id,
        transactionId: transaction_id
      },
      toAdditionalInfos: {
        encryptedFromName: encrypted_from_name,
        encryptedFromPhone: encrypted_from_phone,
        fromUserId: from_user_id,
        fromPartnerUserId: from_partner_user_id,
        transactionId: transaction_id
      }
    }

2.0 -> 1.0
body = {
      localCashAmount: amount,
      baseExchangeRate: std_rate,
      usdSpreadExchangeRate: usd_rate,
      actionType: amount > 0 ? PrepaidCardWalletGift::TYPE[:TO] : PrepaidCardWalletGift::TYPE[:FROM],
      additionalInfos:
        amount > 0 ? {  # amount가 양수이면 무조건 1.0 유저 -> 2.0 유저
          encryptedFromName: encrypted_from_name,
          encryptedFromPhone: encrypted_from_phone,
          opponentUserId: opponent_user_id,
          opponentPartnerUserId: opponent_partner_user_id,
          transactionId: transaction_id
        } : {           # amount가 음수이면 무조건 2.0 유저 -> 1.0 유저
          encryptedToName: encrypted_to_name,
          encryptedToPhone: encrypted_to_phone,
          opponentUserId: opponent_user_id,
          opponentPartnerUserId: opponent_partner_user_id,
          transactionId: transaction_id
        }
    }

1.0 -> 2.
body = {
      localCashAmount: amount,
      baseExchangeRate: std_rate,
      usdSpreadExchangeRate: usd_rate,
      actionType: amount > 0 ? PrepaidCardWalletGift::TYPE[:TO] : PrepaidCardWalletGift::TYPE[:FROM],
      additionalInfos:
        amount > 0 ? {  # amount가 양수이면 무조건 1.0 유저 -> 2.0 유저
          encryptedFromName: encrypted_from_name,
          encryptedFromPhone: encrypted_from_phone,
          opponentUserId: opponent_user_id,
          opponentPartnerUserId: opponent_partner_user_id,
          transactionId: transaction_id
        } : {           # amount가 음수이면 무조건 2.0 유저 -> 1.0 유저
          encryptedToName: encrypted_to_name,
          encryptedToPhone: encrypted_to_phone,
          opponentUserId: opponent_user_id,
          opponentPartnerUserId: opponent_partner_user_id,
          transactionId: transaction_id
        }
    }
```