cityofboston.gov is the city’s old IIS webserver, hosted in its datacenter and serving legacy pages and ASP webapps. While almost all popular content has been migrated to Boston.gov, some important webapps remain.

**Decomission plans:** Delete files that are hidden by redirects, migrate any remaining useful content, reimplement the remaining webapps with the latest brand, re-deploy as a simple Apache server to handle `.htaccess`-based redirects.

### Remaining Apps (Incomplete. See documentation links.)
* [Dog licenses](Dog-licenses)
* [Assessing online](Assessing-online)
* [No-Tow](No-Tow)

### Links
* **Production:** https://www.cityofboston.gov/
* **Private S3 Archive:** s3://cob-digital-archives/cityofboston.gov/ (Very private, contains passwords.)

### Contacts
* **Maintenance Engineering:** Satyen Shah
* **Migration Engineering:** Fin Hopkins
* **Product:** Reilly Zlab
* **Content Migration:** James Duffy

### Documentation
* [Digital Apps Review](https://docs.google.com/a/boston.gov/spreadsheets/d/1P6aBfR0rlltQgrCupTcvCvO70HzViQe6HxI3IiJWLXA/edit?usp=drive_web)
* [Cityofboston.gov audit](https://docs.google.com/spreadsheets/d/1iCRiCTp3KmoAo85fm0WzXJPAFoPmyaZ2mkikNC5IqQs/edit#gid=2122183305) — November 2017 accounting of the directories and redirects
