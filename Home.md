Protect your Ruby apps from bad actors. RateLimit allows you to set permissions as to whether certain number of feature calls are valid or not for a specific entity (user, phone number, email address, etc...).

This gem mainly provides brute-force protection by throttling attempts for a specific entity id (i.e user_id).

## Usage

1. Throttling
2. Configuration
3. Global Callbacks
4. [RateLimit::Result](https://github.com/catawiki/rate-limit/wiki/RateLimit::Result)
5. [RateLimit::Errors::LimitExceededError](https://github.com/catawiki/rate-limit/wiki/RateLimit::Errors::LimitExceededError)
