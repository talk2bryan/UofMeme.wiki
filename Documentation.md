UofMeme can be accessed at http://ec2-18-221-244-183.us-east-2.compute.amazonaws.com/

### About the dev. and production environments
* Versions for Ruby:
  * Rails: 5.2.0.beta2
  * Ruby: 2.4.1
  * RVM: 1.29.3

* System dependencies:
  * Development Environment
    * Ubuntu 14.04 LTS (32-bit version)
  * Production Environment
    * 16.04.3 LTS (64-bit version) hosted on AWS EC2

### Running UofMeme locally

#### Definition(s)
```sh
PROJECT_FOLDER =  "/location/of/cloned/project/on/host/computer"
```
* Get and set up the vagrant image [here](https://github.com/talk2bryan/UofMeme/wiki/Set-up-Vagrant)
* Clone the repository into ``` $PROJECT_FOLDER```.
```sh
$ git clone git@github.com:talk2bryan/UofMeme.git
```
* In ``` $PROJECT_FOLDER```, run the following commands:
```sh
$ bundle
$ rake
$ bin/rails db:migrate RAILS_ENV=development  # Migrate db and set environment to development
$ rails s
```
* Open your browser and go to ```localhost:3000``` to interact with application locally


### Architecture
#### Model-View-Controller

### Tests and Continuous Integration
Each component has a suite of unit tests and Travis CI is used for Continuous Integration tests.

### Deployments and rollbacks
* https://github.com/talk2bryan/UofMeme/wiki/Deployment-and-Rollback-Instructions