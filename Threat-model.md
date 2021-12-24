# Threat model based on data flows
We have used a Security Development Lifecycle (SDL) approach called STRIDE to find security threats. The idea is that software comes under a predictable set of threats, which can be found using these 6 categories (source: [Microsoft Threat Modeling](https://docs.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)): 
* Spoofing: Involves illegally accessing and then using another user's authentication information, such as username and password
* Tampering: Involves the malicious modification of data. Examples include unauthorized changes made to persistent data, such as that held in a database, and the alteration of data as it flows between two computers over an open network, such as the Internet
* Repudiation: Associated with users who deny performing an action without other parties having any way to prove otherwise—for example, a user performs an illegal operation in a system that lacks the ability to trace the prohibited operations. Non-Repudiation refers to the ability of a system to counter repudiation threats. For example, a user who purchases an item might have to sign for the item upon receipt. The vendor can then use the signed receipt as evidence that the user did receive the package
* Information Disclosure: Involves the exposure of information to individuals who are not supposed to have access to it—for example, the ability of users to read a file that they were not granted access to, or the ability of an intruder to read data in transit between two computers
* Denial of Service: Denial of service (DoS) attacks deny service to valid users—for example, by making a Web server temporarily unavailable or unusable. You must protect against certain types of DoS threats simply to improve system availability and reliability
* Elevation of Privilege: An unprivileged user gains privileged access and thereby has sufficient access to compromise or destroy the entire system. Elevation of privilege threats include those situations in which an attacker has effectively penetrated all system defenses and become part of the trusted system itself, a dangerous situation indeed

Having understood this approach, we have created 5 data flow diagrams that cover several processes, going from logging in, CRUD of tenants or events, to the physical scan of the QR code with the bank app of the guest. 
Each data flows causes several security threats. You can find the Threat Model, (Data Flow Diagrams and Analysis) in the GitHub folder web-app-hexclan/threatmodel/.

Next step is to analyze every threat to see if we accept or mitigate the risk.

An overview of potential threats and mitigation strategies is listed hereunder. This list is inspired by the [OWASP Top 10 - 2021](https://owasp.org/Top10/).

# A01 - Broken access control
## Back-end
- [Laravel Sanctum](https://laravel.com/docs/8.x/sanctum) as authentication system via API tokens. Stateless authentication. **Status:** implemented
- Tenant app knows 3 authorisation categories: admin, manager, seller. Middlewares are used to check permissions. Unauthorised users do not reach controller methods. The principle of least privilege is applied. **Status:** implemented 
- Open API endpoints to be subject to rate limits. This is the case of `api/register`, `api/login` and `api/pincode/{user}` **Status:** implemented 
- CORS configuration not applicable to native mobile app front-end. **Status:** closed
- Login details to infrastructure to be stored in .env files only. No hardcoding of credentials. **Status:** implemented

# A02 - Cryptographic failures
## Back-end
- REST API to be exposed over HTTPS with a TLS certificate. **Status:** implemented
- All sensitive information to be saved in encrypted form in the database. For password storage, hash algorithms supported by Laravel (bcrypt) should be used. **Status:** pwds stored in hash form. Other data is not encrypted at rest.

# A03 - Injection
## Back-end
- [Laravel Eloquent](https://laravel.com/docs/8.x/eloquent)'s query builder to act as security against SQL injection attacks. **Status:** implemented
- CSRF protection to be provided by Laravel Sanctum API. **Status:** not applicable to rest api, closed

## Front-end
- User-supplied data to be validated and sanitized by Android app before submission. **Status:** TODO

# A04 - Insecure design
## Back-end
- Multitenancy architecture segregates data from tenants and acts as "natural" protection against unauthorized information disclosure. **Status:** implemented 

# A05 - Security misconfiguration
## Back-end
- Debug and dev dependencies ([laravel-debugbar](https://github.com/barryvdh/laravel-debugbar),...) to be excluded from production environment. **Status:** implemented
- Team should review need to import packages which could potentially increase attack surface. **Status:** dependabot activated, third-party dependencies kept to absolute minimum
- Optional: include [Snyk](https://snyk.io/) to scan js packages. **Status:** TODO

# A06 - Vulnerable and outdated components
## Back-end
- All dependencies to be kept up date. **Status:** implemented

# A07 - Identification and authentication failures
## Back-end
- Cf. [A01](https://github.com/EHB-TI/web-app-hexclan/wiki/Threat-model#back-end)

# A08 - Software and data integrity failures
## Back-end
- Set-up a secure deployment pipeline. **Status:** TODO

# A09 - Security logging and monitoring failures
## Back-end
- Login attempts to be logged via built-in [Monolog](https://laravel.com/docs/8.x/logging#introduction). **Status:** logging is not yet implemented, TODO

# A10 - Server side request forgery
## Back-end
- Optional: URL destination to be enforced with a positive allow list. **Status:** not applicable to REST api