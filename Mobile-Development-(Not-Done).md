# React Native

## Getting Started
You will need Node, the React Native command line interface, a JDK, and Android Studio.

**NOTE: You might have to increase the disk size of your VM from the default 10GB to ~35GB for Android Studio. Follow this [guide](https://stackoverflow.com/questions/11659005/how-to-resize-a-virtualbox-vmdk-file).**

1. Install **Node**
   ```sh
      $ curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
      $ sudo apt-get install -y nodejs
      $ sudo apt-get install -y build-essential
   ```

2. Install **React Native CLI** 
   ```sh
   $ sudo npm install -g react-native-cli
   ```

3. Install recent version of **JDK 11** 
   ```sh
   $ sudo apt-get update && apt-get upgrade
   $ sudo apt-get install software-properties-common
   $ sudo add-apt-repository ppa:linuxuprising/java
   $ sudo apt-get update
   $ sudo apt-get install oracle-java11-installer
   ```

   Make sure you have Java installed and check for the version by running
   ```sh
   $ java -version
   ```

   Output should be something like: 
   ```sh
   Java(TM) SE Runtime Environment (build 11.0.1+13-LTS) 
   Java HotSpot(TM) 64-Bit Server VM (build 11.0.1+13-LTS, mixed mode) 
   ```

   ### Set the JAVA_HOME variable
   Find the Java installation path by running
   ```sh
   $ sudo update-alternatives --config java
   ```
   Copy the installation path and open the file "/etc/environment"
   ```sh
   $ sudo gedit /etc/environment
   ```
   Add the following line at the end of the file:
   ```sh
   JAVA_HOME="/your/java/installation-path"
   ```
   Save the file and then reload it. Then use "echo" to test if JAVA_HOME is set properly
   ```sh
   $ source /etc/environment
   $ echo $JAVA_HOME
   ```
   The output should be your Java installation path. 

4. Set up Android development environment
   ### Install Android Studio
   - Download Android studio from [here](https://developer.android.com/studio/). 
   - Unzip the downloaded .zip file and run: 
      ```sh
      $ ./android-studio/bin/studio.sh 
      ```
   - Make sure the following boxes are checked upon installation: **Android SDK, Android SDK Platform, Android Virtual Device**
   - Also, make sure the Android SDK is installed in your home folder (~/Android/Sdk)
   - Once setup has finalized and you're presented with the Welcome screen, proceed to the next step.
   ### Install the Android SDK
   - Android Studio installs the latest Android SDK by default. Building a React Native app with native code, however, requires the Android 8.1 (Oreo) SDK in particular. Additional Android SDKs can be installed through the SDK Manager in Android Studio.
   - The SDK Manager can be accessed from the "Welcome to Android Studio" screen. Click on "Configure", then select "SDK Manager".
   - Select the "SDK Platforms" tab from within the SDK Manager, then check the box next to "Show Package Details" in the bottom right corner. Look for and expand the Android 8.1 (Oreo) entry, then make sure the following items are checked: **Android SDK Platform 27** & **Intel x86 Atom_64 System Image** and/or **Google APIs Intel x86 Atom System Image**
   
   - Next, select the "SDK Tools" tab and check the box next to "Show Package Details" here as well. Look for and expand the "Android SDK Build-Tools" entry, then make sure that 27.0.3 is selected.
   - Finally, click "Apply" to download and install the Android SDK and related build tools.

   ### Configure the ANDROID_HOME environment variable
   - Add the following lines to your $HOME/.bash_profile config file:
      ```
      export ANDROID_HOME=$HOME/Android/Sdk
      export PATH=$PATH:$ANDROID_HOME/emulator
      export PATH=$PATH:$ANDROID_HOME/tools
      export PATH=$PATH:$ANDROID_HOME/tools/bin
      export PATH=$PATH:$ANDROID_HOME/platform-tools
      ```
   - Type **source $HOME/.bash_profile** to load the config into your current shell. Verify that ANDROID_HOME has been added to your path by running **echo $PATH**

5. **Watchman**
   ```sh
   $ git clone https://github.com/facebook/watchman.git
   $ cd watchman
   $ git checkout v4.9.0  # the latest stable release
   $ sudo apt-get install -y autoconf automake build-essential python-dev
   $ ./autogen.sh
   $ ./configure
   $ make
   $ sudo make install
   $ watchman --version

***

NOTE: Make a **local.properties** file in mobile/UofMeme/android/ and edit the sdk.dir with your username. 


## Libraries
1. Navigate to **UofMeme/mobile/** directory
2. Install React Native libraries
   ```sh
   $ npm install native-base --save
   $ npm install react-navigation --save
   $ npm install react-native-gesture-handler --save
   $ npm install react-native-vector-icons --save
   ```
   To ensure all dependencies are loaded, 
   ```sh
   $ npm install
   ``` 

3. Install peer dependencies
   ```sh
   $ react-native link
   ```