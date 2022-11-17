## Updating to latest commit
1. Fetch changes from https://github.com/YunoHost-Apps/ecko_ynh branch `testing` to your fork of ecko_ynh (same for acropolis_ynh)
1. `git pull`
1. Run `./bump_version.rb`
1. Commit and PR against testing (merge immediately if you have permissions).
1. Create PR against master.

## Testing on a YunoHost server
_This will delete data so only attempt on a test server!_

1. Login to the terminal as admin
1. `sudo yunohost app remove ecko`
1. `sudo yunohost app install -f https://github.com/YunoHost-apps/ecko_ynh/tree/testing`