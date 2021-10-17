This table contains an overview of potential threats and mitigation strategies. This list is inspired by the OWASP Top 10 2021.

# A01 - Broken Access Control
## Back-end
- Laravel Sanctum as authentication system via API tokens. 
- Only tenant admin is allowed to modify entities, unprivileged users are only able to generate transactions (principle of least privilege). 
- Rate limit API endpoints 
- CORS configuration to prevent access from unauthorized/untrusted origins.

## Front-end
