In progress by RZ:

Takes form data from a component on Boston.gov (example here: https://www.boston.gov/departments/emergency-management#sign-up-for-alerts) and and processes it with the CodeRed API.
 
[CodeRed](https://www.onsolve.com/solutions/products/codered/?nabe=4761028343889920:0&utm_referrer=https%3A%2F%2Fwww.google.com%2F) is a software used by the City to send emergency notifications. People need to opt into the system.

We have a proxy application that sits in the middle, because CodeRed/Alert Boston requires you to login every time before interacting with it, the front end UI of Alert Boston does not match up with the City's brand, and we can not easily integrate/embed the Alert Boston/CodeRed UI into boston.gov: https://public.coderedweb.com/cne/en-US/BFB5F355FAB8 (this does the same thing as the form on boston.gov)

Alert Boston sign up: https://public.coderedweb.com/cne/en-US/BFB5F355FAB8

boston.gov/emergency-management (https://www.boston.gov/departments/emergency-management)
Component on boston.gov


Need to move from Heroku to AWS
Links
Staging: https://registry-certs.digital-staging.boston.gov/
GitHub:
App: CityOfBoston/registry-certs
Payments webhook server: CityOfBoston/payment-webhooks-server
Contacts
Product: Josh Gee
App Engineering: Fin Hopkins
Fulfillment Engineering: Scott Blackwell, Rich Oliver
Documents
Database requirements for creating / querying orders
Funeral home usability script
Testing/Iteration
UI Iterations


 
Database 70% full [received notification] > Fin will address this as they port from AWS to Heroku
Debt bash?
Alert Boston can do multilingual, the new system can’t yet (https://github.com/CityOfBoston/boston.gov/issues/882)
Color issue: blue text on blue background (https://github.com/CityOfBoston/boston.gov/issues/727) -- Reilly update ticket 
Matt will create wiki with links for things line Code Red API docs and create a better README
