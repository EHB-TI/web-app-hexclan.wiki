This table contains an overview 

| Tech stack | OWASP Top 10 2021| Threat | Strategy |
| --- | --- | --- | --- |
| back-end | A01| Broken Access Control | - Laravel Sanctum as authentication system via API tokens. 
- Only tenant admin is allowed to modify entities, unprivileged users are only able to generate transactions (principle of least privilege). 
- Rate limit API endpoints 
- CORS configuration to prevent access from unauthorized/untrusted origins.
|