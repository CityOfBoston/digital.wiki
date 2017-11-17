The contact form app does three things:
* Send email to feedback@boston.gov (and other addresses) from forms on Boston.gov and other sites.
* Record times it takes to send responses to feedback emails via a webhook from the email sender.
* Handle newsletter subscription requests by making API calls to Upaknee.

It has no public UI and serves just as an AJAX endpoint (via CORS) for Boston.gov HTML forms.

It has a volume and response time dashboard behind a password, as well as the Sidekiq dashboard.

### Links
* **Production**: https://contactform.boston.gov/ – [Sidekiq dashboard](https://contactform.boston.gov/sidekiq)
* **GitHub**: [CityOfBoston/cob-contact](https://github.com/CityOfBoston/cob-contact)

### Contacts
* **Engineering**: Fin Hopkins
