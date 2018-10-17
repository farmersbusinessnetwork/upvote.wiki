## Todo
- [ ] merge our FBN branch to our master branch and delete our FBN branch.  To see our changes we can run this: https://github.com/google/upvote/compare/1acc010f9f81968fdc8a96893490797dac9b4a0e...farmersbusinessnetwork:fbn  where in this case I put the SHA1 of the last commit that was merged (i can create script to facilitate this)

- [ ] create a deploy script which will ensure that certain critical changes are in the branch
- [ ] Enable periodic DB backups in google land, research how to roll back.
- [ ] Research rolling back a GAE deploy
- [ ] Create wiki with emergency instructions

## Bugs Logged against Google
- [ ] Their "emergency" button/mode doesn't say what to does, and does not seem to work: https://github.com/google/upvote/issues/22
- [ ] Updating default client mode causes all hosts to get reset: https://github.com/google/upvote/issues/21
- [ ] Filter hosts by primary user: https://github.com/google/upvote/issues/20 (amohr implemented it on our side)
- [ ] Getting XSRF errors: https://github.com/google/upvote/issues/15
- [ ] How to work with service account: https://github.com/google/upvote/issues/16
- [ ] Prevent upvote controlling client mode: https://github.com/google/upvote/issues/11
- [ ] Fix Awaiting Votes view: https://github.com/google/upvote/issues/10