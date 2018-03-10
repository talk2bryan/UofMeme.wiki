1. Log into deploy
```sh
$ ssh deploy
```
2. Switch to mysql
```sh
$ mysql -u root -p
``` 
  Enter the password for root

3. Switch the database to uofmeme_app_production
```sh
$ use uofmeme_app_production
```
4. Truncate the table you want to delete (for example posts table)
```sh 
$ truncate table posts;
```