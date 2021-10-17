This table contains an overview of potential threats and mitigation strategies. This list is inspired by the OWASP Top 10 2021.

# A01 - Broken access control
## Back-end
- [Laravel Sanctum](https://laravel.com/docs/8.x/sanctum) as authentication system via API tokens. TBD if stateless authentication is sufficient or if stateful (cookies) layer needs to be added.
- Only tenant admin is allowed to modify entities, unprivileged users are only able to generate transactions (principle of least privilege). 
- API endpoints to be subject to rate limits. 
- CORS configuration to prevent access from unauthorized/untrusted origins.
- Login details to infrastructure to be stored in .env files only. No hardcoding of credentials.

# A02 - Cryptographic failures
## Back-end
- All sensitive information to be saved in encrypted form in the database. For password storage, hash algorithms supported by Laravel (bcrypt) should be used.
- All sensitive data to be encrypted at rest. Configure MySQL dbs. Specific configuration of db servers TBD following deployment approach.

# A03 - Injection
## Back-end
- [Laravel Eloquent](https://laravel.com/docs/8.x/eloquent)'s query builder to act as security against SQL injection attacks.

## Front-end
- User-supplied data to be validated and sanitized by Android app before submission.

# A04 - Insecure design
## Back-end
- Multitenancy architecture segregates data from tenants and acts as "natural" protection against unauthorized information disclosure. 

# A05 - Security misconfiguration
## Back-end
- All dependencies to be kept up date.
- Debug and dev dependencies ([laravel-debugbar](https://github.com/barryvdh/laravel-debugbar),...) to be excluded from production environment.
- Team should review need to import packages which could potentially increase attack surface. 
- Optional: include [Snyk](https://snyk.io/) to scan js packages.

# A06 - Vulnerable and outdated components
## Back-end
- Optional: transfer core pieces functionality from packages to codebase to avoid unmaintained components. 

# A07 - Identification and authentication failures
## Back-end
- Cf. [A01](https://github.com/EHB-TI/web-app-hexclan/wiki/Threat-model#back-end)

# A08 - Software and data integrity failures
## Back-end
- Set-up a secure deployment pipeline.

# A09 - Security logging and monitoring failures
## Back-end
- Login attempts to be logged via built-in [Monolog](https://laravel.com/docs/8.x/logging#introduction).

# A10 - Server side request forgery
## Back-end
- Optional: URL destination to be enforced with a positive allow list.