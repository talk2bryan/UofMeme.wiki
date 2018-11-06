Dear esteemed engineers:
Follow these steps to set up your machine to emulate the production environment of your peers. 


### Step 1: Setup virtual Ubuntu Machine
Get a working LTS version of by following [the Vagrant setup guide](https://github.com/talk2bryan/UofMeme/wiki/Vagrant:-From-zero-to-LTS)

### Step 2: Post-installation steps
- Open your favorite terminal (it should already be from Step 1).

#### Finish MySQL installation
```
  $ sudo mysqld --initialize --explicit_defaults_for_timestamp
```
   **Note:** If this does **NOT** produce an error, got to the [Run the application](https://github.com/talk2bryan/UofMeme/wiki/Engineering-Setup-Instructions/_edit#run-the-application-for-the-first-time) step.

If an error occurs then do the following:
```
  $ sudo cd /var/lib
  $ sudo rm -r mysql
  $ sudo mkdir mysql
  $ sudo chown mysql:mysql mysql
  $ sudo chmod 700 mysql  
```
  Then modify the privileges for the root user.
  1. Open and edit `/etc/mysql/mysql.conf.d/mysqld.cnf`:

      ``` $ sudo gedit /etc/mysql/mysql.conf.d/mysqld.cnf ```

  2. Add `skip-grant-tables` under `[mysqld]`
  3. Save the file.
  4. In Terminal:  
```
    $ sudo service mysql restart // Restart mysql.
    $ mysql -u root
    mysql> flush privileges;
    mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY ''; // This sets root password to an empty string
    mysql> exit;
```
  5. Go back to `/etc/mysql/mysql.conf.d/mysqld.cnf` and remove that line: `skip-grant-tables`
  6. Save and close the file
  7. Restart mysql service
  8. Finally, run ``` $ sudo mysqld --initialize --explicit_defaults_for_timestamp ```


#### Run the application for the first time.
```
  $ cd UofMeme/server
  $ rake db:create
  $ rails db:environment:set RAILS_ENV=development
  $ rails db:reset
  $ rails db:migrate
  $ rake // Run tests to make sure everything is working properly.
  $ rails s // Start up the app on the local server.
``` 
- Open a web browser ond see the app running on `localhost:3000`