1. Log into deploy
```sh
$ ssh deploy
```
2. Switch to mysql
```sh
$ mysql -u root -p
``` 
3. Enter the password for root

4. Switch the database to uofmeme_app_production
```sh
$ use uofmeme_app_production
```
5. Truncate the table you want to delete (for example posts table)
```sh 
$ truncate table posts;
```