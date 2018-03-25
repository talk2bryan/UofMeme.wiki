# Getting Started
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
    "@expo/vector-icons": "^6.3.1",
    "expo": "^25.0.0",
    "native-base": "^2.3.10",
    "react": "16.2.0",
    "react-native": "https://github.com/expo/react-native/archive/sdk-25.0.0.tar.gz",
    "react-native-vector-icons": "^4.0.1",
    "react-navigation": "^1.5.7",
    "tcomb-form-native": "^0.6.11"
  },
  "devDependencies": {
    "babel-jest": "^23.0.0-alpha.0",
    "enzyme": "^3.3.0",
    "enzyme-adapter-react-16": "^1.1.1",
    "enzyme-to-json": "^3.3.3",
    "jest": "^22.4.2",
    "jest-expo": "^25.1.0",
    "jest-serializer-enzyme": "^1.0.0",
    "react-addons-test-utils": "^15.6.2",
    "react-dom": "^16.2.0",
    "react-test-renderer": "^16.2.0"
  },
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "jest-expo",
    "transformIgnorePatterns": [
      "node_modules/(?!react-native|expo|react-navigation|native-base-shoutem-theme|@shoutem/theme|@shoutem/animation|@shoutem/ui|tcomb-form-native)"
    ],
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
# Running Tests
1. Navigate to the **/UofMeme/mobile** directory
2. Run the following command to test the Android application:
```sh
$ npm test
```
## Note: 
If tests fail with the following message:
```sh
Received value does not match stored snapshot 1.
```
Run this command to create an updated snapshot:
```sh
$ npm test -- -u
```