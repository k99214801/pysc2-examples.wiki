```
def migrate_prepaid_info(user:)
    wallet_balance_list = user.prepaid_card_wallet
                              .reject { |prepaid_card_wallet| prepaid_card_wallet.transfer_currency == "KRW" }
                              .map do |prepaid_card_wallet|
      currency = prepaid_card_wallet.transfer_currency

      # 1.0 조정으로 인해서 transfer_balance와 point_balance가 깨진 케이스 존재(transfer_balance < point_balance)
      # 2.0으로 마이그레이션 작업할 때 조치
      # ref BACK-449
      if prepaid_card_wallet.transfer_balance - prepaid_card_wallet.point_balance < 0.0
        if prepaid_card_wallet.transfer_balance <= 0.0
          cash_balance = prepaid_card_wallet.transfer_balance
          point_balance = 0.0
        else
          cash_balance = 0.0
          point_balance = prepaid_card_wallet.transfer_balance
        end
      else
        cash_balance = prepaid_card_wallet.transfer_balance - prepaid_card_wallet.point_balance
        point_balance = prepaid_card_wallet.point_balance
      end

      {
        currency: currency,
        cash_balance: cash_balance,
        point_balance: point_balance
      }
    end
```