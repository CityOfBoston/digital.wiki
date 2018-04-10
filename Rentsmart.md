#### Project Background
* Project came out of Department of Neighborhood Development (DND)
* Qlarion built 
* When originally developed open data portal didn’t exist/wasn’t in its current state to be used
could use ckan API
* Launched publicly early August 2017 - no known issues or outages since launch

#### Iterations
* Been rebuilt a few different times
* Original version was built with additional data sources, but was parred down to show valuable info quickly
* Initially very GIS focused

#### Technology used
* Hosted on heroku [by Qlarion since launched]
* Uses heroku resources - uses single production dyno
* Could most likely be moved to AWS [down the road], but would need to rethink infrastructure/architecture a little. Could potentially use elastic beanstalk.
* Built in php and javascript
* Bootstrap front end [Sebastian advised on this at some point]
* Data services (SAP) sits on City side. Every night loads/nightly job into postgres database (data services drops data then PHP to post gres to stage the data/make it look nice). SAP = ATl platform. PHP script to get data to website.
* Assurance that the data runs before page load is set within the code.
*index.html - served on apache

#### Some known data sources:
* ISD
* Lagan/311 (uses Lagan field for 311)
* Assessing
* Open question: Are there more?

#### Areas for improvement
* Adjust dynos and other heroku resource (to bring cost of app down)
* Adjust data source/feed set up
** Need to switch 311 data source to salesforce
** Revisit entire structure: Qlarion estimated would probably take 1 week of time to switch the data sources and restructure data 