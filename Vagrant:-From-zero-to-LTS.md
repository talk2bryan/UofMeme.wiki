# Vagrant Set-up Instructions.
Things you need:
- Download and install VirtualBox (5.2.x).
    - And VirtualBox Guest Additions 
- Install Vagrant on your  machine
    - [Get Vagrant here for your machine type](https://www.vagrantup.com/downloads.html)

#### Definition(s)
```sh
WORK_SPACE_LOCATION =  "/location/of/project/on/host/computer"
VM username: vagrant
VM password: vagrant
```
##### Get pem file for AWS access
Ask me for the `uofmeme64.pem` file. 

[If running Linux OS] Store it in SSH home folder using the following command:

```sh
$ mv ~/Downloads/uofmeme64.pem ~/.ssh/
```
**Note:** Vagrant copies the file from this location. Change `$SOURCE_DIR/` in the Vagrantfile you will download in the following steps to reflect the location of `uofmeme64.pem` on your computer.

##### Get Vagrant set-up scripts
Download `step_1.sh`, `step_2.sh` and `cleanup.sh` from [here](https://gist.github.com/talk2bryan/688bdec0318b7459eadcce5ae320fdc5) and save them in the location you will be executing the following vagrant commands from.

##### Create the Virtual Environment
```sh
$ vagrant init ubuntu/xenial64
```
This creates a Vagrant file in the directory. Replace this file with [this Vagrantfile](https://gist.github.com/talk2bryan/25a295301b24df89403c77494eb007c4)

Now start box:
```sh
    $ vagrant up
```
This will start the machine with a Command Line Interface, don't fret you got this :+1:

When the machine starts, you will enter the username and password given above. 
> username: **vagrant**

> password: **vagrant**

- Run set-up scripts:
    ```sh
    $ ./step_1.sh // Follow prompts like "Hit [ENTER], etc...". System Restart Required
    $ ./step_2.sh
    ```
- DO NOT set root user password for mysql. Just hit [ENTER}
- Pick **lightdm** when asked for display manager 

- Your VM will restart with a GUI, yaay!
- On system restart, choose vagrant user and enter password.
- You will get a prompt to upgrade to 18.04.LTS, **don't upgrade!**

##### Set console to run as login shell
- Open a Terminal window: `Ctrl + Alt + T`
- Click on the Profiles tab
- Select your profile (usually Unnamed) and click Edit.
- Click on Command tab
- Check box 'Run command as a login shell'
- Restart terminal

##### Clone Repository
- Set up Git usename and email:
    ```sh
    $ git config --global user.name "FirstName LastName"
    $ git config --global user.email "email@provider.com" # GitHub associated email address
    ```
- Generate your SSH public key:
     ```sh
    $ ssh-keygen -t rsa -C "yourName@vagrant" // yourName is one word, can be camelcase. 
    
    Hit [ENTER] throughout the rest of the prompts.
    ```
- Add your key to your GitHub account. Find instructions [here](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

- Now, come back to your vagrant machine, in `WORK_SPACE_LOCATION` and clone repository using:
    ```sh
        $ git clone git@github.com:talk2bryan/UofMeme.git
    ```
- Finally, remove scripts
    ```sh
    $ ./cleanup.sh
    ```

You're all set up!