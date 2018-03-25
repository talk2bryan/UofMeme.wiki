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
# Running Tests
1. Navigate to the **/UofMeme/mobile** directory
2. Run the following command to test the Android application:
```sh
$ npm test
```
## Note: 
If tests fail with the following message:
```sh
Received value does not match stored snapshot <snapshot #>.
```
Run this command to create an updated snapshot:
```sh
$ npm test -- -u
```