### Disable Santa Locally
> sudo launchctl unload /Library/LaunchDaemons/com.google.santad.plist

### Diffing against google/upvote/master
> https://github.com/google/upvote/compare/1acc010f9f81968fdc8a96893490797dac9b4a0e...farmersbusinessnetwork:master

replace the sha1 with the last merged sha1

### Setting up your local gcloud
gcloud auth login
gcloud config set account [YOUR_FBN_EMAIL]
gcloud config set project santaupvote


### Deploying
> PROJ_ID="santaupvote" bazel run upvote/gae:monolith_binary.deploy -- ${PROJ_ID} app.yaml santa_api.yml

### Cleaning build directory
> bazel clean --expunge

### Example API endpoints
https://santaupvote.appspot.com/api/web/votes/query
https://santaupvote.appspot.com/api/web/users/query
https://santaupvote.appspot.com/api/web/alerts/APPLIST/ALL
https://santaupvote.appspot.com/api/web/settings/FailsafeAdministrators