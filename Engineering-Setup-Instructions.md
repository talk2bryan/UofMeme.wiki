Dear esteemed engineers:
Follow these steps to set up your machine to emulate the production environment of your peers. 


### Step 1: Setup virtual Ubuntu Machine
Get a working LTS version of by following [the Vagrant setup guide](https://github.com/talk2bryan/UofMeme/wiki/Vagrant:-From-zero-to-LTS)

### Step 2: Post-installation steps
- Open your favorite terminal (it should already be from Step 1).
```
  $ sudo mysqld --initialize --explicit_defaults_for_timestamp
  $ sudo mysql
  mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY ''; // This sets root password to an empty string
  mysql> exit;
  $ cd UofMeme/server
  $ rake db:create
  $ rails db:environment:set RAILS_ENV=development
  $ rails db:reset
  $ rails db:migrate
  $ rake // Run tests to make sure everything is working properly.
  $ rails s // Start up the app on the local server.
``` 
- Open a web browser ond see the app running on `localhost:3000`