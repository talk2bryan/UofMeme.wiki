# React Native

## Getting Started
You will need Node, the React Native command line interface, a JDK, and Android Studio.

**NOTE: You might have to increase the disk size of your VM from the default 10GB to ~20GB for Android Studio. Follow this [guide](https://stackoverflow.com/questions/11659005/how-to-resize-a-virtualbox-vmdk-file).**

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

3. Install recent version of **JDK 1** 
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
   - Unzip the downloaded .zip file to /usr/local/
      ```sh
      $ sudo /usr/local/android-studio/bin/studio.sh 
      ```
   - Make sure the following boxes are checked: **Android SDK, Android SDK Platform, Android Virtual Device**


