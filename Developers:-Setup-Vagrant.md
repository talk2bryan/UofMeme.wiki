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
Download `memedev.pem` from [here](https://www.dropbox.com/s/veq9c4ccqhe2dk5/memedev.pem?dl=0). Store it in SSH home folder.
```sh
$ mv ~/Downloads/memedev.pem ~/.ssh/
```
**Note:** Vagrant copies the file from this location. Change `$SOURCE_DIR/` in the Vagrantfile you will download in the following steps to reflect the location of `memedev.pem` on your computer.

##### Add Vagrant Box
If using a Linux machine...
```sh
$ vagrant box add hashicorp/precise32
```
Or use the equivalent command for your host machine OS.

##### Create the Virtual Environment
```sh
$ vagrant init hashicorp/precise32
```
This creates a Vagrant file in the directory. Replace this file with [this Vagrantfile](https://gist.github.com/talk2bryan/25a295301b24df89403c77494eb007c4)

Now start box:
```sh
    $ vagrant up
```
Wait till Vagrant runs post-installation and mounts Guest Additions. The machine will restart, enter username and password. 
**Please wait till script finishes running on host terminal before you continue!!!**
##### On the Ubuntu 12.04 LTS 32-bit box
>Welcome to Ubuntu 12.04.5 LTS (GNU/Linux 3.2.0-23-generic-pae i686). Welcome to your Vagrant-built virtual machine.
> **Note:** If asked for password for login info; 
> username: **vagrant**
> password: **vagrant**

- Update libraries and required tools.
    ```sh
    $ sudo apt-get update && sudo apt-get upgrade -y # select sda1 for GRUB installation location
    $ sudo apt-get install git curl -y
    ```
- Get and run post-installation scripts
    **Note:** For some reason, running `./post_install_script.sh` completes without errors one in 3 times. But, if you run the commands one at a time, you get the desired behaviour - which I found really frustrating.
    ```sh
    $ curl -o get_files.sh http://www3.cs.umanitoba.ca/~wodih/dev/get_files.txt
    $ chmod 755 ./get_files.sh && ./get_files.sh
    $ sudo ./postinstall.sh
    $ ./post_install_script.sh # Or execute content line by line if errors occur.
    $ sudo reboot
    ```
- Run Rails installation Script on reboot
    ```sh
    $ ./install_rails.sh
    ```

##### Clone Repository
- Set up Git usename and email:
    ```sh
    $ mkdir $WORK_SPACE_LOCATION
    $ cd $WORK_SPACE_LOCATION
    $ git config --global user.name "FirstName LastName"
    $ git config --global user.email "ldap@domain.com" # GitHub associated email address
    ```
- Set up SSH key for GitHub access. Find instructions [here](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
- Clone repository using:
    ```sh
        $ git clone git@github.com:talk2bryan/UofMeme.git
    ```
- Now, your directory structure looks like this:
```
WORK_SPACE_LOCATION
|-UofMeme
```
##### Set up GUI by Installing Ubuntu Desktop
**Note:** When prompted to choose X display manager, select **lightdm**
 ```sh
 $ cd
 $ ./install_ubuntu_desktop.sh
 ```
 - Restart machine
 - On restart, accept upgrade to 14.04 LTS.
     - If it requests for admin password, set the password of `root` to `vagrant` or whatever. [Here's how](https://gist.github.com/talk2bryan/d7a397914d9eda6183e4fbefb58a1126)
    - Try again. (From the Updates menu).
