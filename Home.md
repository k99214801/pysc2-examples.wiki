  Rack::Attack.throttle('request by ip', limit: 1, period: 1.seconds) do | request |
    if request.post?
      if request.path.match(charge_api_url_pattern) || request.path.match(refund_api_url_pattern)
        message = "#{request.request_method}:#{request.path}:#{request.ip}"
        Rails.logger.debug(message)
        message
      end
    end