Came out of DND

Qlarion built as a “product” with an “indefinite license”

Original requirements weren’t entirely laid out

Initially very GIS focused

Rebuilt a few different times

Original version was built with police data

Qlarion been hosting since launch first one

On heroku now
uses heroku resources

Could be moved to AWS
potentially elastic beanstalk

Built in php and Javascript
Bootstrap front end
Data services (SAP) - sits on City side. Every night loads/nightly job into postgres database (data services drops data then PHP to post gres [to stage the data/make it look nice])
SAP = ATl platform
PHP script to get data to website
Ensure that the data runs before page load -- set within the code
index.html - served on apache

Post gres backend databases

Data sources:
- ISD
- Lagan/311

Uses Lagan field for 311
Need to switch 311 to salesforce

Need to switch out data sources
Feeds update every night
Uses assessing data

When developed open data portal didn’t exist/wasn’t in its current state to be used
could use clan API

Bandwidth for hosting: single production dyno

Since launch no issues or outages

probably 1 week of time to switch the data sources and restructure data which qlarion could do [if we wanted]