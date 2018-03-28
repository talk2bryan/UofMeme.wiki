# Server Tests
There are two test suites. Run the `rake` command to view tests written in `server/spec`, `rails test` and `rails test:system` to view tests written in `server/test`.
### rake
* It begins by running the various unit and integration tests
* Finally, it runs the system tests.
   * The system tests is driven by `:selenium_chrome_headless`, which doesn't open a browser. 
   * To change this, refer to line 5 of the post_system_spec.rb located at `UofMeme/server/spec/system/post_system_spec.rb`, and line 6 of the user_system_spec.rb located at `UofMeme/server/spec/system/post_system_spec.rb`
* Dependencies:
   * The system tests require Google Chrome/Chromium to be installed. Simply run `sudo apt-get install chromium-browser`. Without this, the system tests would fail.
### rails test
Runs the various unit and integration tests
### rails test:system
Runs a single system test for user creation. It opens up a browser.

## Test Coverage
### Unit Tests
* Includes tests for the various methods of the controllers
* Includes tests for the various models, and defined characteristics of the models
* Includes tests for the various routes
### Integration tests
* Includes tests for how the various controllers interact
* includes tests for the api
### System/Acceptance Tests
* Tests user creation, login, and logout
  * User sign up with valid credentials
  * User sign up with invalid credentials
  * User login with valid credentials
  * User login with invalid credentials
  * User logout
* Tests post creation by  a user
  * uploading an image
  * submitting an invalid posts
* Tests the buttons of the various pages, to ensure that they route to the correct page

# Mobile Tests
