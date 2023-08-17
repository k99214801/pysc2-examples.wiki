```
# API 호출 제한 기능 클래스
# frozen_string_literal: true

module Rack
  class Attack
    class Cache
      def key_and_expiry(unprefixed_key, period)
        @last_epoch_time = Time.now.to_i
        # Add 1 to expires_in to avoid timing error: https://git.io/i1PHXA
        # 위 이슈에 대해서 아직
        expires_in = period
        ["#{prefix}:#{unprefixed_key}", expires_in]
      end
    end

    module StoreProxy
      class RedisCacheStoreProxy < BaseProxy
        def self.handle?(store)
          store.class.name == "ActiveSupport::Cache::RedisCacheStore"
        end

        def increment(name, amount = 1, **options)
          count = redis.incrby(name, amount)
          Rails.logger.info("[RACK ATTACK] incrby#{name}, #{count}")
          if count == 1 && options[:expires_in]
            Rails.logger.info("[RACK ATTACK] expire #{name}, #{count}")
            redis.expire(name, options[:expires_in].to_i)
          end
          count
        end
      end
    end
  end
end

class Rack::Attack
  # 서버 구동 시 레디스 연결(X connection pool)
  Rack::Attack.cache.store = ActiveSupport::Cache::RedisCacheStore.new(url: ENV["TOONG_RATE_LIMITER_REDIS_URL"])

  # /api/{version} 은 중요한 패스가 아니라고 판단하여 정규식 패턴에서 제외

  post_patterns = [
    /^.*(users\/)([0-9]*\/)(card_wallet\/)([A-Z]*\/)(charge\/?)$/,
    /^.*(users\/)([0-9]*\/)(card_wallet\/)([A-Z]*\/)(refund\/?)$/,
    /^.*(users\/)([0-9]*\/)(card)$/
  ]

  delete_patterns = [
    /^.*(users\/)([0-9]*\/)(card\/)([0-9]*)$/
  ]

  # 1초동안 1건의 충전/환불 요청만 허용
  # redis set value => rack::attack:27933237:request by ip:post:/api/v2/users/{user_id}/card_wallet/{currency}/charge:{remote_addr}
  Rack::Attack.throttle('request by ip', limit: 1, period: 1.second) do | request |
    if request.post? || request.delete?
      message = "#{request.request_method}:#{request.path}:#{request.ip}"
      Rails.logger.debug(message)
      message
    end
  end

  Rack::Attack.throttled_responder = lambda do | request |
    [429, {}, [JSON.generate({"code" => "3000", "message" => "너무 많은 요청을 보냈습니다.", "debug_message" => "Too Many Request, #{request.path}"})]]
  end
end

```