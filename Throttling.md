## WIP

The throttle method expects the following options

| Option           | Description                                                                     | Examples                              |
| ---------------- | ------------------------------------------------------------------------------- | ------------------------------------- |
| topic            | The topic you would like to throttle                                            | "login", "send_sms", "redeem_voucher" |
| value            | The identifier of the unique entity that is throttled based on the topic limits | user_id, phone_number, voucher_code   |
| raise_errors     |                                                                                 |                                       |
| only_failure     |                                                                                 |                                       |


The `throttle` method checks if the given value did exceed the defined limits for the given topic. If the limit is exceeded then it returns [RateLimit::Result](https://github.com/catawiki/rate-limit/wiki/RateLimit::Result) Object, where `result.success?` will be `false`. Otherwise, it increments the attempts counter in the cache and sets `result.success?` to `true`.

#### Example
```ruby
result = RateLimit.throttle(topic: :login, value: 123)

if result.success?
  # Do something
end
```