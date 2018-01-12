Takes form data from a component on Boston.gov and processes it with the CodeRed API (it’s a vendor that is a national notification system: phone calls, text alerts for emergencies for things like snow storms).
We have a proxy application that sits in the middle because the CodeRed API requires you to login every time before interacting with it
Alert Boston: https://public.coderedweb.com/cne/en-US/BFB5F355FAB8 (this does the same thing as the form on boston.gov)

boston.gov/emergency-management (https://www.boston.gov/departments/emergency-management)
https://www.boston.gov/departments/emergency-management#sign-up-for-alerts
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
