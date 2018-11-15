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
5. Delete all records from a table (without dropping the table itself). For example, posts table:
```sh 
$ delete from posts;
```