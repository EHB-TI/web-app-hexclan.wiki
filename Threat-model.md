This table contains an overview of potential threats and mitigation strategies. This list is inspired by the OWASP Top 10 2021.

# A01 - Broken Access Control
## Back-end
- [Laravel Sanctum](https://laravel.com/docs/8.x/sanctum) as authentication system via API tokens. TBD if stateless authentication is sufficient or if stateful (cookies) layer needs to be added.
- Only tenant admin is allowed to modify entities, unprivileged users are only able to generate transactions (principle of least privilege). 
- Rate limit API endpoints 
- CORS configuration to prevent access from unauthorized/untrusted origins.

## Front-end

# A02 - Cryptographic failures
## Back-end
- Save all sensitive information in encrypted form in the database. For passwords, use hash algorithms supported by Laravel (bcrypt).
- Encrypt all sensitive data at rest. TBD following deployment approach.

# A03 - 