Rails or Rack?

- Username (or email, whatever) / password
- Log in
  - via request/response
  - via ajax
- Log out (of current session, of all sessions)
- Change password
- Change username
- Reset password
- Invite
- Optional remember user (always per device) - between sessions via cookie, not within session
- Configurable remember duration
- Optional 2fa + reset tokens
  - TOTP is both time-limited and one-time
- Optional rate limiting
- Model agnostic; e.g. User, Person, whatever
  - does QV need to know the model being used?  Ideally not, but:
  - what about knowing which request parameters to use?
  - when looking up user by remember token, how to know which model to look in?
- View agnostic
- Email notification on credential change
- HMAC tokens
- Optional check password against pwned passwords
- OWASP best practices
- Optional last_seen_at
- Require authentication for controller actions
- Login bypass for integration testing
- Maintain own session instead of using Rails's.  Then easy to base on Rackk.
- Distinguish [sessions](https://github.com/jeremyevans/rodauth/blob/b48965e089b54d1245c04b94bb52126bb57dbc36/doc/active_sessions.rdoc) from remember-tokens.

See also:

- https://github.com/jeremyevans/rodauth#features-
- https://github.com/wardencommunity/warden

Examples:

```ruby
requires_authentication(:login)
requires_authentication(:login, :2fa)
requires_authentication(as: :person)
```

Ideally we don't need to touch any models at all.  Instead pass a model to an authenticator:

```ruby
Authenticator.authenticates?(user, password)
```