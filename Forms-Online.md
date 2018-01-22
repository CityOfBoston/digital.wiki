Opening statement goes here.

### Links
* **Staging:** https://registry-certs.digital-staging.boston.gov/
* **GitHub:**
  * **App:** [CityOfBoston/registry-certs](https://github.com/CityOfBoston/registry-certs)
  * **Payments webhook server:** [CityOfBoston/payment-webhooks-server](https://github.com/CityOfBoston/payment-webhooks-server)

### Contacts
* **Product:** Josh Gee
* **App Engineering:** Fin Hopkins
* **Fulfillment Engineering:** Scott Blackwell, Rich Oliver

### Documents
* [Database requirements for creating / querying orders](https://docs.google.com/a/boston.gov/spreadsheets/d/1aOCB5_9XsYby-Z-57ByH-i5rZu-VDmXq03MHR-wWNF4/edit?usp=sharing)
* [Funeral home usability script](https://docs.google.com/a/boston.gov/document/d/1LqCO1s300tryn_LWHsFtoZQf41Vg1HLoVUnvoc8HhEI/edit?usp=sharing)

### Testing/Iteration
* [UI Iterations](https://registry-certs.digital-staging.boston.gov/storybook/?selectedKind=Nav&selectedStory=normal%20page&full=0&down=1&left=1&panelRight=0&downPanel=storybook%2Factions%2Factions-panel)


https://github.com/CityOfBoston/Forms

Known bugs/how to resolve:
Hello, I attempting to customize submission email notifications. I want to have a 'full name' field show up in the subject of the email but the only field (out of a handful of fields) available for me to map is a single line input field. Any thoughts?
5:51 pm
December 22

Hey there, is the Full Name field assigned to a specific signer? 
sorry what do you mean

Sometimes if fields are assigned to a specific signer, they can't be pulled into the email subject. 
But actually are you working with a SeamlessDocs (PDF) or Web Form? Could you send me a link to your form?
https://boston.seamlessdocs.com/forms/builder/CO17121000048706650
They shouldn't be assigned to a specific signer
we want whatever applicant put in their name to appear in the subject line

I see. Try using a Single Line field for Full Name, instead of the Full Name field. That should work. 