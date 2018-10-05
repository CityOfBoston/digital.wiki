This page is used to track how services use shared resources so that they don’t conflict.

The ALBs’s Target Listener rules each need their own unique priority value. The priorities themselves don’t matter, since each rule is distinct based on the `Host` header, but they all have to be different.

Redis supports up to 16 separate databases. We combine Redis users into the same cluster because clusters are expensive / overkill on their own for _e.g._ just tracking Sidekiq jobs.

### AppsStagingAlb

Used for all staging environment apps. Publicly accessible.

**Listener Priorities:**

1: AppsStaging-RegistryCerts<br/>
2: AppsStaging-311<br/>
3: AppsStaging-PaymentWebhooks<br/>
4: AppsStaging-ContactForm<br/>
5: AppsStaging-311-Staging<br/>
7: AppsStaging-CodeRedProxy<br/>

### AppsProdAlb

Used for some prod environment apps. Limited to only accept traffic from the City network and Incapsula’s reverse proxies.

**Listener Priorities**

_none yet_

### AppsPublicAlb

Used for prod environment apps that don’t need to be behind Incapsula. Publicly accessible.

**Listener Priorities:**

1: AppsProd-BidSite<br/>
2: AppsProd-PaymentWebhooks<br/>
3: AppsProd-Mayors24<br/>
4: _unused_<br/>
5: AppsProd-ContactForm<br/>
7: AppsProd-CodeRedProxy<br/>
8: AppsProd-RegistryCerts<br/>

### AppsStagingRedis

**Databases:**

0: _unused_<br/>
1: ContactForm
2: Access Boston

### AppsProdRedis

**Databases:**

0: _unused_<br/>
1: ContactForm
2: Access Boston