Dear esteemed engineers:
Follow these steps to set up your machine to emulate the production environment of your peers. 


### Step 1: Setup virtual Ubuntu Machine
Get a working LTS version of by following [the Vagrant setup guide](https://github.com/talk2bryan/UofMeme/wiki/Vagrant:-From-zero-to-LTS)

### Step 2: Post-installation steps
- Open your favorite terminal (it should already be from Step 1).

#### Finish MySQL installation
```
  $ sudo mysql
    mysql> flush privileges;
    mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY ''; // This sets root password to an empty string
    mysql> flush privileges;
    mysql> exit;
```
##### [OPTIONAL]: Make MySQL more secure by running the security script. 
```
  $ mysql_secure_installation // Follow the prompts.
```

##### Verify MySQL is running
```  
  $ sudo service mysql restart
  $ systemctl status mysql.service
```
### Step 3: Change the username of your dev machine from vagrant.
Use [this guide](https://askubuntu.com/a/34075) to achieve this. Please use a name that correctly identifies you!  (e.g.) `john-doe`

### Step 4: Run the application for the first time.
```
  $ cd UofMeme/server
  $ source ~/.rvm/scripts/rvm
  $ bundle
  $ rake db:create
  $ rails db:environment:set RAILS_ENV=development
  $ rails db:reset
  $ rails db:migrate
  $ rake // Run tests to make sure everything is working properly.
  $ rails s // Start up the app on the local server.
``` 
- Open a web browser ond see the app running on `localhost:3000`


### Step 5: Change username on dev machine
The default username will be `vagrant`. We don't want this for a number of good reasons. Please use a unique alias say `jdoe` for `John Doe`.

Ref: [this](https://github.com/talk2bryan/UofMeme/issues/173) issue.