# React Native and Expo
U of Meme is built on React Native and Expo. React Native is a library for making native apps based on ReactJS. Expo has a few libraries and tools that build on React Native which makes development easier (get up and running instantly and it comes bundled with APIs that simplify common tasks in apps). 

## Getting Started
1. **Node** and **Java Development Kit**
   * Install Node
      ```sh
      $ curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
      $ sudo apt-get install -y nodejs
      $ sudo apt-get install -y build-essential
      ```
   * Install JDK 8 from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

2. Install **React Native CLI** 
   ```sh
   $ npm install -g react-native-cli
   ```

3. Install **Yarn** 
   ```sh
   $ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
   $ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
   $ sudo apt-get update && sudo apt-get install yarn
   ```

4. Setup **Android Emulator** with **API 23 or above** if you're opting on using one. 
   
   > **Note**: You can skip this step: Expo Client (more later)
   



## Working on Expo
1. Download [XDE](https://docs.expo.io/versions/latest/introduction/installation.html) (Expo Development Environment). XDE is a standalone desktop app that takes care of creating projects, viewing logs, opening the app on your device, publishing, etc. 

2. Use an **Android Emulator** or download the **Expo Client** (from the App Store for iOS or Play Store for Android) on your personal device. 
   * If you are using the Expo client on your device, click **Share** on the XDE and scan the QR code from your device. 


 

## Versions
* react-native-cli: 2.0.1
* react-native: 0.52.0
* NodeJS: v9.8.0
* openjdk version: 1.8.0_141
* yarn: 1.5.1


