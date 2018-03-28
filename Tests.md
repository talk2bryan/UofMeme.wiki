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
## Getting Started
1. Navigate to the **/UofMeme/mobile** directory
2. Install **Jest** & **Enzyme** libraries using either ``yarn add -dev`` or ``npm i --save-dev``
```sh
$ yarn add -dev jest babel-jest react-test-renderer jest-serializer-enzyme jest-expo react-addons-test-utils react-dom 
$ yarn add -dev enzyme enzyme-adapter-react-16 enzyme-to-json
```
3. In **package.json** your code should look like the following:
```sh
{
  "main": "node_modules/expo/AppEntry.js",
  "private": true,
  "dependencies": { 
  //Dependencies here
  },
  "devDependencies": { 
  //devDependencies here
  },
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "jest-expo",
    
    //other jest options here
    
    "snapshotSerializers": [
      "enzyme-to-json/serializer"
    ]
  }
}

```
4. In **.babelrc** add ``"react-native"`` to ``"presets": ["babel-preset-expo"]``:
```sh
//Your presets should now look like this
"presets": ["babel-preset-expo", "react-native"]
```
## Running Tests
1. Navigate to the **/UofMeme/mobile** directory
2. Run the following command to test the Android application:
```sh
$ npm test
```
### Note: 
If tests fail with the following message:
```sh
Received value does not match stored snapshot <snapshot #>.
```
Run this command to create an updated snapshot:
```sh
$ npm test -- -u
```