# Getting Started
1. Navigate to the **/UofMeme/mobile** directory
2. Install **Jest** & **Enzyme** libraries using either ``yarn add -dev`` or ``npm i --save-dev``
```sh
$ yarn add -dev jest babel-jest react-test-renderer jest-serializer-enzyme jest-expo react-addons-test-utils react-dom 
$ yarn add -dev enzyme enzyme-adapter-react-16 enzyme-to-json
```
3. In **package.json** add the following:
```sh
  "scripts": {
    "test": "jest"
  },
  "jest": {
    "preset": "jest-expo",
    "snapshotSerializers": [
      "enzyme-to-json/serializer"
    ]
  }
```
4. In **.babelrc** add the following:
```sh
//Add "react-native" to this array
"presets": ["babel-preset-expo"]
```
# Running Tests
1. Navigate to the **/UofMeme/mobile** directory
2. Run the following command:
``sh
$ npm test
``