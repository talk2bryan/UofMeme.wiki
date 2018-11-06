UofMeme can be accessed at http://ec2-3-16-108-107.us-east-2.compute.amazonaws.com/

### API Endpoints
The API exposes the following RESTful endpoints.

|**Endpoint**                 |   **Functionality**            |
|-----------------------------|--------------------------------|
|GET /api/v1/users	              | List all the posts             |
|POST /api/v1/users               | Create a new user              |
|GET /api/v1/users/:id            | Get a user                     |
|POST /api/v1/users/:id	      |	Create a new post              |
|GET  /api/v1/posts/:id	      |	Get a post                     |
|POST /api/v1/login               | Create a new login             |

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
* Install ImagaMagick: ``` sudo apt-get install -y imagemagick ```
* Install RMagick: ``` sudo apt-get install -y imagemagick libmagickcore-dev libmagickwand-dev ```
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

#### Running the Mobile Native App
  * See the [Android Wiki Page](https://github.com/talk2bryan/UofMeme/wiki/Android-Development)


### Architecture
#### Model-View-Controller

**Model:** This handles the interaction with our database, performs the business logic, as well as data validation. Those are currently found in `app/models`

**View:** These are the content and layout information sent back to the browser. The implementation can be found in `app/views`

**Controller:** Directly in charge of traffic between parts. The controllers parses data submissions, user requests, as well as cookies. They also return the response body and metadata to the server. The implementation can be found in `app/controllers`

The server architecture can be found at https://github.com/talk2bryan/UofMeme/wiki/Server-Architecture

### Tests and Continuous Integration
* Each component has a suite of unit tests.
* We also are using the _**rspec-rails**_ testing framework. Refer to [rspec-rails homepage](https://github.com/rspec/rspec-rails)
* And _**Travis CI**_ is used for Continuous Integration tests.
* **You need to install Google Chrome/Chromium in order for System/Acceptance tests to pass**
* More details can be found on the [Tests wiki page](https://github.com/talk2bryan/UofMeme/wiki/Tests)

### Deployments and rollbacks
* https://github.com/talk2bryan/UofMeme/wiki/Deployment-and-Rollback-Instructions