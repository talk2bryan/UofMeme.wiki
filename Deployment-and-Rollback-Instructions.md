## Deploys
First ensure you have the most recent changes on your machine, before deploying with Capistrano.
```sh
$ git pull origin master
$ cap production deploy
```

## Rollbacks
There are 5 saved releases at each point in time located at ```~/apps/UofMeme/releases``` in the production server, each named with a timestamp.
* Rollback to previously deployed version:
```sh
$ cap production deploy:rollback
```
* Rollback to a particular version **(err from doing this, except you know what you're doing):**
```sh
$ cap production deploy:rollback ROLLBACK_RELEASE=$TIMESTAMP

