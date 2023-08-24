post_patterns = [
    /^.*(users\/)([0-9]*\/)(card_wallet\/)([A-Z]*\/)(charge\/?)$/,
    /^.*(users\/)([0-9]*\/)(card_wallet\/)([A-Z]*\/)(refund\/?)$/,
    /^.*(users\/)([0-9]*\/)(card)$/
  ]

  delete_patterns = [
    /^.*(users\/)([0-9]*\/)(card\/)([0-9]*)$/
  ]

  Rack::Attack.throttle('request by ip', limit: 1, period: 1.seconds) do | request |
    if request.post?
      if request.path.match(charge_api_url_pattern) || request.path.match(refund_api_url_pattern)
        message = "#{request.request_method}:#{request.path}:#{request.ip}"
        Rails.logger.debug(message)
        message
      end
    end