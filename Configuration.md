
Customize the configuration by adding the following block to `config/initializers/rate_limit.rb`

```ruby
RateLimit.configure do |config|
  config.redis             = Redis.new
  config.fail_safe         = true
  config.default_interval  = 60
  config.default_threshold = 2
  config.limits_file_path  = 'config/rate-limit.yml'
  config.on_success = proc { |result|
    # Success Logic Goes HERE
    # result.topic, result.value
  }
  config.on_failure = proc { |result|
    # Failure Logic Goes HERE
    # result.topic, result.value,  result.threshold,  result.interval
  }
end
```

#### Define Limits

The `config/rate-limit.yml` should include the limits you want to enforce on each given topic. In the following format:

```yaml
topic:
  threshold: interval
```

##### Example

* maximum `2` login attempts per `60` seconds
* maximum `1` send sms attempts per `60` seconds
* maximum `5` send sms attempts per `300` seconds
* maximum `10` send sms attempts per `3000` seconds

```yaml
login:
  2: 60
send_sms:
  1: 60
  5: 300
  10: 3000
```