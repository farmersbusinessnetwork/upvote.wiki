## Santa

### Disable Santa Locally
> sudo launchctl unload /Library/LaunchDaemons/com.google.santad.plist

### Santa Docs
- https://santa.readthedocs.io/en/latest/

## Upvote

### Backup/Restore
We're currently doing bi-weekly backups, configured via `cron.yaml`.  In order to see, and restore a backup go to https://console.cloud.google.com/datastore/settings?organizationId=485344983296&project=santaupvote, and then click `Open Datastore Admin`.  There you can see a list of the backups and restore any of them

### Diffing against google/upvote/master
> https://github.com/google/upvote/compare/1acc010f9f81968fdc8a96893490797dac9b4a0e...farmersbusinessnetwork:master

replace the sha1 with the last merged sha1

### Setting up your local gcloud
```
gcloud auth login
gcloud config set account [YOUR_FBN_EMAIL]
gcloud config set project santaupvote
```

### Deploying
Replacing default "auto" version:
> fbn/deploy.py

With custom version:
> fbn/deploy.py --version v2

NOTE: If you deploy with a custom version, you need to migrate/split clients to the new version: https://console.cloud.google.com/appengine/versions?organizationId=485344983296&project=santaupvote&serviceId=santa-api&versionssize=50

### Cleaning build directory
> bazel clean --expunge

### Example API endpoints
https://santaupvote.appspot.com/api/web/votes/query
https://santaupvote.appspot.com/api/web/users/query
https://santaupvote.appspot.com/api/web/alerts/APPLIST/ALL
https://santaupvote.appspot.com/api/web/settings/FailsafeAdministrators