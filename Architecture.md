# General

The web app ('hexclan') architecture will follow the model of a segregated back-end and front-end. 

For maximum flexibility, the app is architectured as a [multitenancy](https://docs.google.com/presentation/d/1uw7CnvVn1RNS6t2Ws6Wr4eewWqSuv5lb9ox39LX1V_s/edit?usp=sharing). In essence, this allows each user of the app to have its data being stored in a separate database. In this way, it will be possible to use hexclan for events organised within the EhB but other schools/associations would also be able to use it. Instead of having a user being able to create any number of events, the app will enable any number of users (aka tenants) to create any number of events.

Using a multitenancy model with split databases increases flexibility, but also extends the attack surface. Remediations are described in the [threat model](https://github.com/EHB-TI/web-app-hexclan/wiki/Threat-model).

End-users are split up in three groups: 
- Admins on the central application ("super-admins"). Will be in charge of administering tenants.
- One admin on the tenant application. Will have a complete overview on entities linked to that tenant. Will be able to perform CRUD operations on unprivileged end-users, events, lists, categories, items and transactions.
- Unprivileged end-users on the tenant application. They will be able to perform CRUD operations on transactions. These end-users take the role of sellers and show the QR code of the transaction to buyers. Buyers are not end-users of hexclan and are outside the domain scope.

For more details on the entities, please refer to the [class diagram](https://drive.google.com/file/d/1Fr3ZVQVh-uXGzs7_ZzJ7FTrkzya6pmpT/view?usp=sharing). Can be opened on <https://www.diagrams.net/> without login or on Visual Studio Code with the appropriate extension.

# Back-end

The back-end is powered by a Laravel REST API. The API exposes endpoints which are consumable by the front-end. The precise data format of the API responses is yet to be determined. Most of the endpoints will be classic CRUD endpoints, with the exception of the transaction entity which will also generate a unique QR code server-side in line with EPC specs.

# Front-end

At this stage of the project, the front-end solution is yet to be determined. The team is assessing following options:
1. The best solution for the use-case is to develop an android app. This would enable unprivileged end-users to display the QR codes on their device screen easily.
2. Another solution would be to consume the API in a mobile-friendly Vue app. This app could be a SPA, but this is not a requirement. The app will have to transmit the incoming data to its rendering/templating engine. The app would be run on a mobile web browser.
3. As a back-up option and given time constraints, the team considers to resort to the built-in Laravel templating engine, Blade, to generate the necessary views.