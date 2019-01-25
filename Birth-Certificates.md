The City of Boston's Registry Department manages birth, marriage, and death records for Boston with records dating as far back as 1630. They complete more than 100,000 transactions a year. Their pages are some of the most trafficked parts of [Boston.gov](https://www.boston.gov/) and provide vital services to constituents.

The Department of Innovation and Technology’s (DoIT) Digital Team is bringing these records online. The majority of certificates can currently only be purchased by mail, fax, or in-person. A [web application](https://registry.boston.gov/death) to order death certificates launched in March 2018 and DoIT is currently building out similar capabilities for birth/marriage certificates.

#### Contacts
- Product Management: Rachel Braun
- Engineering: Fin Hopkins, Jessica Marcus
- Design: Caroline Stjarnborg
- Database/Fulfillment: Rich Oliver, Scott Blackwell
- Subject Matter Expert: Patty McMahon (City Registrar)

### Links

- [Design mockups](https://xd.adobe.com/view/54f75b0a-cc9f-4ff1-5b6c-5247020b7514-22c6/)

### What We're Working On Now
The birth certificates application is currently in development.

There are more constraints with this product than there were with death certificates. State law prohibits access to the records of individuals whose parents were not married when they were born. These *restricted* records create a security and privacy challenge for us to tackle.

### Where We Started
We focused on death certificates first because of the way the laws are structured in Massachusetts. Death certificates are entirely public record throughout the Commonwealth, so there are fewer privacy and security concerns associated with them.

The Registry Department has been working to digitize death certificates over the last few years, building out a database to be used for fulfillment. The database currently has records back to 1956.

We were able to leverage this database to connect it to a user-facing application on [Boston.gov](https://www.boston.gov/) which allows constituents to order death certificates online. Payment processing is routed through [Stripe](https://stripe.com/). The Registry receives the payment as well as the order request and can then ship a certified copy of the death certificate to the constituent by mail.

We successfully launched the death certificates application in March 2018 and have seen increases in online purchases (versus in person or by mail) since implementation. You can read more about the project [here](https://medium.com/innovation-and-technology/bringing-death-certificates-to-life-with-agile-tools-dcb0174cdc1a).