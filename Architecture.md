# General

The web app (codename 'hexclan') architecture will follow the model of a segregated back-end and front-end. 

For maximum flexibility, the app is architectured as a [multitenancy](https://docs.google.com/presentation/d/1uw7CnvVn1RNS6t2Ws6Wr4eewWqSuv5lb9ox39LX1V_s/edit?usp=sharing). In essence, this allows each user of the app to have its data being stored in a separate database. In this way, it will be possible to use hexclan for events organised within the ehb but other schools will also be able to use it. Instead of having a user being able to create any number of events, the app will enable any number of users (aka tenants) to create any number of events. 

End-users are split up in three groups: 
- Admins on the central application. Will be in charge of administering the tenants.
- One admin on the tenant application. Will have a complete overview on entities linked to that tenant. Will be able to perform CRUD operations on unprivileged end-users, events, lists, categories, items and transactions.
- Unprivileged end-users on the tenant application. They will be able to perform CRUD operations on transactions.

For more details on the entities, please refer to the [class diagram](https://drive.google.com/file/d/1Fr3ZVQVh-uXGzs7_ZzJ7FTrkzya6pmpT/view?usp=sharing).

# Back-end

The back-end is powered by a Laravel REST API. The API exposes endpoints which are consumable by the front-end. The precise data formatting of the API responses is yet to be determined. Most of the endpoints will be classic CRUD endpoints, with the exception of the transaction entity which will generate a QR code server-side.