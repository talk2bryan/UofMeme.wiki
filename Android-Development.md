# **React Native and Expo**
UofMeme is built on React Native and Expo. React Native is a library for making native apps based on ReactJS. Expo has a few libraries and tools that build on React Native which makes development easier (get up and running instantly and it comes bundled with APIs that simplify common tasks in apps). 

## Getting Started
1. Install **Node** and **Java Development Kit**
   * Install Node
      ```sh
      $ curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
      $ sudo apt-get install -y nodejs
      $ sudo apt-get install -y build-essential
      ```
   * Install JDK 8 from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

2. Install **React Native CLI** 
   ```sh
   $ sudo npm install -g react-native-cli
   ```

3. Install **Yarn** 
   ```sh
   $ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
   $ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
   $ sudo apt-get update && sudo apt-get install yarn
   ```

4. Setup **Android Emulator** with **API 23 or above** if you're opting on using one. 
   
   > **Note**: You can skip this step: Expo Client (more later)
   
5. Set up **Expo**
   * Download [XDE](https://docs.expo.io/versions/latest/introduction/installation.html) (Expo Development Environment). XDE is a standalone desktop app that takes care of creating projects, viewing logs, opening the app on your device, publishing, etc. 

   * If you are not using an Android Emulator, download the **Expo Client** (from the App Store for iOS or Play Store for Android) on your personal device. 

## Working on Expo
1. Navigate to **UofMeme/mobile/** directory
2. Install React Native libraries
   ```sh
   $ yarn add native-base --save
   $ yarn add @expo/vector-icons --save
   $ yarn add react-navigation --save
   $ yarn add tcomb-form-native --save
   $ yarn add react-native-router-flux --save
   ```
   To ensure all dependencies are loaded, 
   ```sh
   $ yarn
   $ npm install
   ``` 

3. Install peer dependencies
   ```sh
   $ react-native link
   ```

## Running the app
1. On XDE, click **Project** and select **Open Project**. Open the UofMeme/mobile directory.
2. If you have your Android Emulator running, click **Device** and select **Open on Android**. If you downloaded the Expo client, click **Share** and scan the QR code on Expo client. 
   * For Windows OS:- You can run the emulator without starting up android studio. Type  **cd PathToSdkTools\Android\sdk\tools && emulator.exe -avd Nexus_6_API_23** on the command line. Then follow step 2 above to download from expo client.  
3. You should be able to see your app running. 

## Testing 
Jest & enzyme are used to test the Android mobile client. The tests create snapshots of the UI and when the tests are run, it compares the output to what was previously in the snapshot or it updates the snapshot if the changes made were expected.

Find out more about how to test the Android mobile client [here](https://github.com/talk2bryan/UofMeme/wiki/Tests#mobile-tests). 

## Versions
* react-native-cli: 2.0.1
* react-native: 0.52.0
* NodeJS: v9.8.0
* openjdk version: 1.8.0_141
* yarn: 1.5.1


