This is meant to be a complete list, and may not be relevant for all sites. Feel free to add items that come up.

### Around a week before launch

- [ ] Lower TTL time to an hour or so, so that DNS updates will be quick.

### The rest of the tasks

- [ ] Add performance and analytics modules (Google analytics, Redis, entitycache, beancache, etc)
- [ ] Obtain SSL certificate (CLIENT w/ developer and/or Pantheon help)
- [ ] Run final migration
- [ ] Confirm payment processor is set to live mode
- [ ] Google analytics in settings.php
- [ ] Mailchimp, Mandrill, Mollom, Salesforce and other 3rd party integrations configured for live, in settings.php
- [ ] Disable Dev modules
- [ ] Turn off error reporting
- [ ] Check/update admin and default site email addresses
- [ ] Set caching and and performance settings
- [ ] Enable Redis Cache in Pantheon settings
- [ ] Enable New Relic in Pantheon settings
- [ ] Pro Account on Pantheon (CLIENT)
- [ ] Add domains to Pantheon
- [ ] Enable SSL on Pantheon
- [ ] Ensure that SSL is enforced site-wide, or at least on all payment related pages
- [ ] Test redirect code on live environment, by updating local hosts file
- [ ] Add redirects from pages of old site in settings.php
- [ ] Schedule backups
- [ ] Confirm access to DNS control (CLIENT)
- [ ] Update DNS to IP or domain name listed in Pantheon control panel. (CLIENT) [Pantheon Article](http://helpdesk.getpantheon.com/customer/portal/articles/385443#verifying-your-ssl-ip)

### Domain related information to gather

Domain registration, DNS, Email, etc. is in the realm of the client or their sysamdin, not ThinkShout. This information is mainly so that we know where we fit in, and so the client is clear on what they need to do.

- Domain registration: Where is it registered? Does it need to move to a different registrar?
- Email: Where is email hosted? Will the site launch affect email routing and delivery?
- DNS: Where is DNS handled? Do we update DNS at current DNS host, or use new DNS servers? Record anything special about current DNS entries.
- Subdomains: Are there any subdomains used for separate things?
- Additional domains: .net, .org, .info, etc.
- SSL: Is SSL currently in use? Use existing cert? New cert needed?
- Outside services: Do any outside services care about where the domain is hosted? e.g. signatures from server, or special key.

## Client communication

- Pantheon cost monthly: $100 for pro account + $30 for SSL ability.

### Other examples, for reference

- [GivingForum RA Launch Steps](https://docs.google.com/a/thinkshout.com/document/d/114z5L8i0LisJbdcWSv2v94njbkoxjhBQniCNugTGNgA/edit)
- [Technical Launch Checklist](https://docs.google.com/a/thinkshout.com/document/d/1ZqWVp-s2kXJBEV7pmBH8_bzQHlIVaja_j99exKSxbg8/edit)
