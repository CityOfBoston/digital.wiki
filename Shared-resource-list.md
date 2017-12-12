This page is used to track how services use shared resources so that they don’t conflict.

The ALBs’s Target Listener rules each need their own unique priority value. The priorities themselves don’t matter, since each rule is distinct based on the `Host` header, but they all have to be different.

Redis supports up to 16 separate databases. We combine Redis users into the same cluster because clusters are expensive / overkill on their own for _e.g._ just tracking Sidekiq jobs.

### AppsStagingAlb

**Listener Priorities:**

1: AppsStaging-RegistryCerts<br/>
2: AppsStaging-311<br/>
3: _unused_<br/>
4: AppsStaging-ContactForm<br/>
5: AppsStaging-311-Staging<br/>

### AppsProdAlb

**Listener Priorities**

_none yet_

### AppsPublicAlb

**Listener Priorities:**

1: AppsProd-BidSite<br/>
2: _unused_<br/>
3: AppsProd-Mayors24<br/>
4: _unused_<br/>
5: AppsProd-ContactForm<br/>

### AppsStagingRedis

**Databases:**

0: _unused_<br/>
1: ContactForm

### AppsProdRedis

**Databases:**

0: _unused_<br/>
1: ContactForm