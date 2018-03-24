# Getting Started
1. Navigate to the **/UofMeme/mobile** directory
2. Install **Jest** & **Enzyme** libraries using either ``yarn add -dev`` or ``npm i --save-dev``
```sh
$ yarn add -dev jest babel-jest react-test-renderer jest-serializer-enzyme react-addons-test-utils react-dom enzyme enzyme-adapter-react-16 enzyme-to-json
```
3. In **package.json** add the following:
```sh
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "react-native",
    "snapshotSerializers": [
      "enzyme-to-json/serializer"
    ]
  }
```
4. In **.babelrc** add the following:
```sh
"presets": ["babel-preset-expo",] //Add "react-native" to this array
```
# Running Tests
1. Navigate to the **/UofMeme/mobile** directory
2. Run the following command:
``
$ npm test
``