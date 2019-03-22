This page is used to track how services use shared resources so that they don’t conflict.

Redis supports up to 16 separate databases. We combine Redis users into the same cluster because clusters are expensive / overkill on their own for _e.g._ just tracking Sidekiq jobs.

### AppsStagingRedis

**Databases:**

0: _unused_<br/>
1: ContactForm<br/>
2: Access Boston

### AppsProdRedis

**Databases:**

0: _unused_<br/>
1: ContactForm<br/>
2: Access Boston