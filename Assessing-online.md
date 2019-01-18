
## Contacts

* **Legacy Engineering:** Satyen Shah
* **Assessing Contacts** Phillip (Phil) Cheetam, Francis (Fran) Gavin
* [Smart Team Global](http://www.smartteamglb.com/) [vendor managed by Georges Hawat] updates the abatement and exemption forms that still live on LiquidOffice. Note: long form is for commercial properties; short form is for residential properties

## Copy of code: https://github.com/CityOfBoston/legacy-assessing-online
Fin pulled this into this repo so we'd have a back up of the code somewhere.

## The basic process [as defined by Satyen]:
- on January 1, the Q3 tax bills are mailed out and Satyen updates assessing-search with new property values and tax amounts
- constituents can apply for abatements in January, and for exemptions through March
- assessing-search, on the individual parcel page, gives constituents a link to PDF abatement/exemption forms during the application period
- the served PDF forms have some property info (parcel id, address, ownername, etc) prefilled on top
- constituents fill, print, sign, and deliver their forms
- links disappear from assessing-search after the deadlines pass

Satyen's role is:

- mid-december, Satyen gets an email from assessing about getting ready for Jan 1
- assessing has a contractor who updates the PDF forms (the year is hardcoded on the top)
- the contractor uploads the forms to liquidoffice
- Satyen sends assessing a test link showing how it will look after January 1

There's an old .NET app on the old WWW server that takes a constructs a liquidoffice URL containing the parcel attributes, and redirects the visitor to it.  I double check it works - don't have to modify anything.


### Info about app [not gathered from Satyen, but from random sources]
* Data goes into the DMZ. Satyen and Fran work together to get this updated.
* Stayen updates the FY and the barcode start numbers [believe on the web app], as well as updates the Sample PDFs.  
* There is some sort of export from Tyler/iNovah for payment data export. This is usually done in some coordination between Sundar/Georges/Collections. Potentially including: A daily export from Tyler/Inovah SQL to DMZ SQL containing real-estate tax payment history. Specifically, 1) historical billed tax amounts 2) payments, adjustments, other charges, and 3) current balance for each parcel. The legacy web application where the data is presented is here: https://www.cityofboston.gov/assessing/paymentinfo.asp?parcelid=0504203000&taxyear=prev/. There is an existing daily export from Tyler in general.

## Related assessing info (from Satyen)
* From 2015: Assessing's public disclosure period starts tomorrow (11/13/15) and runs through the 24th.  Mass cities and towns do this every three years by state law, making a hard update to all property values.  The new values will be presented in boston.gov/assessing/search/.  If a constituent chooses, they can request assessing take a second look at a value by filling out boston.gov/assessing/revaluation. It's usually a quiet process. In 2012 there were 900 requests.

## Info on Assessing Forms (research/tickets completed by Josh Gee): https://github.com/CityOfBoston/Forms/issues?q=is%3Aopen+is%3Aissue+label%3AAssessing

## Info on Assessing Contact Form
* The [assessing contact form](https://www.cityofboston.gov/assessing/contactform.asp) has not been moved into boston.gov because we could not match workflow that Assessing needed to date. It inserts a record into assessing's SQL containing details, and sends an email to assessing@cityofboston.gov saying that a new request was submitted. TRAC then has some application they use to view the SQL records.

The historical reasons behind the dedicated assessing contact page was:
1) force constituents to enter structured responses, include a parcelid, etc
2) TRAC had/has a ticket-like process for constituent requests

Phil spoke with Christine Silva and the correspondence database, as it is known here, not only tracks request and response times, but also provides the reporting on that information which is required for our BAR metrics. 