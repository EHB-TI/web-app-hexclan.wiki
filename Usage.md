# General
The API developed in this project is designed for a specific front-end. It is inspired by REST API architecture but is not meant to be consumed by any client on the internet.

# Authentication
- The tenant admin should communicate his/her email to the central admin. This information is required to create the tenant and inject the tenant admin in the tenant database.
- As soon as the tenant is created, the tenant admin registers by sending a post request to `api/register` with his name, email and password. If registration succeeds, the user will receive a pin code on his/her mailbox. This pin code is used to verify the email of the user.
- With the pin code, the user sends a post request to `api/login`. Do note that the pin code expires after 5 minutes. If need be, a new token can be requested from the `api/pincode/{user}` route.
- The first action after each login is to sync the event tokens of the user at `api/token/sync`. Event tokens are used to identify the role of the user with respect to a particular event.
- The routes which relate to top-level-entities, nl. user, event, and bank account, expect a user token. The other protected routes expect an event token.
- Other users can be seeded by sending a post request to `api/users`. Event tokens are paired with abilities `write` and `self`. Event tokens are paired with abilities `manager` and `seller`.