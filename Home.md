```
def perform(*args)
    ExchangeRecord.where("is_available = 0 AND status = 'REFUND' AND service_type = 'EXCHANGE' AND exchange_type = 'WU'").find_each(:batch_size => 500) do |refunded_record|
      begin
        # pickup(payout) 처리 여부 체크
        unless refunded_record.wu_transaction.is_paid || refunded_record.wu_transaction.refund_mtcn.nil?
          # pickup(payout) validation
          pickup_params = WuApi.pickup_validation(refunded_record.wu_transaction)
          # pickup(payout) receive
          is_paid = WuApi.pickup(refunded_record.wu_transaction, pickup_params)
          # 정상 payout 처리 완료
          if is_paid
            refunded_record.wu_transaction.is_paid = is_paid
            refunded_record.wu_transaction.save!
          end
        end
      rescue
        next
      end
    end
  end
```