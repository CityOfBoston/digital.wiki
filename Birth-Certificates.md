The Registry manages birth, marriage, and death records for Boston, with records dating as far back as 1630. They complete upwards of 100,000 transactions a year. As a result, they are one of the highest trafficked parts of [Boston.gov](https://www.boston.gov/) and a vital constituent service.

The Department of Innovation and Technology’s (DoIT) Digital Team is bringing these records online. The majority of certificates can currently only be purchased by mail, fax, or in-person. A [web application](https://registry.boston.gov/death) to order death certificates launched in March 2018 and DoIT is currently working on digitizing birth/marriage certificates as well.

### Where We Started
We started by digitizing the ordering process for death certificates because of the way the laws are structured in Massachusetts. Death certificates are entirely public record throughout the Commonwealth, so there are fewer privacy and security concerns associated with them. This made them a good starting place for our team.

Patty McMahon, Boston's Registrar, leads the Registry Department and has been working to manually convert death certificates into a comprehensive database over the past few years. The database currently has records stretching back to 1956.

We were able to leverage this database to connect it to a user-facing application on [Boston.gov](https://www.boston.gov/) which allows constituents to order death certificates online. Payment processing is routed through [Stripe](https://stripe.com/). The Registry receives the payment as well as the order request and can then ship a certified copy of the death certificate to the constituent by mail.

We successfully launched the death certificates application in March 2018 and have seen increases in online purchases (versus in person or by mail) since implementation. You can read more about the project [here](https://medium.com/innovation-and-technology/bringing-death-certificates-to-life-with-agile-tools-dcb0174cdc1a).

### What We're Working On Now
After having digitized the ordering of death certificates, we've moved our focus to doing the same for birth certificates. This will be more complicated to build because state law prohibits access to the records of individuals whose parents were not married when they were born. These *restricted* records create an inherent security and privacy challenge for us to tackle.

The birth certificates application is currently in the planning and early development phase.

#### Contacts
- City Registrar: Patty McMahon
- Product Management: Rachel Braun
- Engineering: Fin Hopkins

### Looking Towards the Future
We plan to develop and launch applications for birth and marriage certificates by Spring 2019.