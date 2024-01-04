```
def perform(*args)
    ExchangeRecord.where("is_available = 1 AND exchange_type = 'WU'").find_each(:batch_size => 500) do |unreceived_record|
      begin
        status = WuApi.query(unreceived_record.wu_transaction)
        # CANCEL_PENDING 의 경우 CANCEL,Refunded 를 제외한 다른 상태값들은 update 불가.
        if unreceived_record.status == CommonConstants::STATUS[:CANCEL_PENDING]
          if status != CommonConstants::STATUS[:CANCELLED] && status != CommonConstants::STATUS[:Refunded] && status != CommonConstants::STATUS[:Canceled]
            status = CommonConstants::STATUS[:CANCEL_PENDING]
          end
        end
      rescue
        next
      end
      # REFUND(환불),PAID(지급) 일경우 상태변경은 수동으로 변경되야함(WU 에서 받는 상태값과는 다름)
      if unreceived_record.status != CommonConstants::STATUS[:REFUND] && unreceived_record.status != CommonConstants::STATUS[:PAID]
        unreceived_record.wu_transaction.update_status(status)
      end
    end

    CancelPendingRecord.where(is_processed: false).find_each(:batch_size => 500) do |cancel_record|
      case (cancel_record.exchange_record.partners.code rescue 'TW')
      when 'WU'
        begin
          status = WuApi.query(cancel_record.exchange_record.wu_transaction)
        rescue
          next
        end
        cancel_record.exchange_record.wu_transaction.update_status(status)
      end
    end
  end
```