# Santa

### Santa Docs
- https://santa.readthedocs.io/en/latest/

## Upvote
## Auth TODO
- [ ] Enable santa client auth
  - [ ] Enable code in upvote (ValidateClient)
  - [ ] Enable client validation in santa (ClientAuthCertificateIssuerCN: https://santa.readthedocs.io/en/latest/deployment/configuration/)
- [x] Restrict login to upvote to FBN employees (see IAP: https://console.cloud.google.com/security/iap?orgonly=true&supportedpurview=project&project=santaupvote&organizationId=485344983296&folder).  Actually did this via application settings: https://console.cloud.google.com/appengine/settings?organizationId=485344983296&project=santaupvote
- have santa use full email addresses as primary user for host

## Security
- Best Practices: 

## Bugs Logged against Google
- [ ] Their "emergency" button/mode doesn't say what to does, and does not seem to work: https://github.com/google/upvote/issues/22
- [ ] Updating default client mode causes all hosts to get reset: https://github.com/google/upvote/issues/21
- [ ] Filter hosts by primary user: https://github.com/google/upvote/issues/20 (amohr implemented it on our side)
- [ ] Getting XSRF errors: https://github.com/google/upvote/issues/15
- [ ] How to work with service account: https://github.com/google/upvote/issues/16
- [ ] Prevent upvote controlling client mode: https://github.com/google/upvote/issues/11
- [ ] Fix Awaiting Votes view: https://github.com/google/upvote/issues/10
- [ ] FBN Enhancements: https://github.com/google/upvote/issues/24

## Emergency instructions
### Disable Santa Locally
> sudo launchctl unload /Library/LaunchDaemons/com.google.santad.plist

### Rolling back DB
Backups are done bi-weekly: https://github.com/farmersbusinessnetwork/upvote/blob/master/upvote/gae/cron.yaml#L23

To roll back go to: https://console.cloud.google.com/datastore/settings?organizationId=485344983296&project=santaupvote

### Rolling back version
You can have multiple versions deployed.  In order to deploy a version