# Vagrant Set-up Instructions.
Things you need:
- Download and install VirtualBox (5.2.x).
    - And VirtualBox Guest Additions 
- Install Vagrant on your  machine
    - [Get Vagrant here for your machine type](https://www.vagrantup.com/downloads.html)
- Download the vagrant image [here](https://mega.nz/fm/transfers)

##### Create the Virtual Environment
```sh
$ vagrant box add uofmeme uofmemebox_no_IDE.box
$ vagrant init uofmeme
$ vagrant up # opens the VM using VirtualBox
```

#### Log in credentials:
```
username: vagrant
password: vagrant
```


#### Install ImageMagick for graphics manipulation
```sh
$ sudo apt-get update
$ sudo apt-get install imagemagick -y
```