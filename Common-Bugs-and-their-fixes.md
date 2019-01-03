## Bootstrap::VERSION had already been initialized warning
To fix this warning, locate this dir on your vagrant machine ```/home/vagrant/.rvm/gems/ruby-2.4.1/gems/bootstrap-4.1.3/lib/bootstrap/version.rb  ```

To locate the dir use the following steps:
```sh
$ cd  /home/vagrant/.rvm/gems/ruby-2.4.1/gems/bootstrap-4.1.3/lib/bootstrap/
$ vim version.rb 
```
Once in the source code of ```version.rb```, replace the `=` signs with `||=` for the constants as in the following example:
```sh
module Bootstrap
 VERSION ||='4.1.3'
 BOOTSTRAP_SHA||='3b558734382ce58b51e5fc676453bfd53bba9201'
end
```
Save and exit the file.


## Problems installing gems on server
If you can successfully build the application on the dev environment without gem errors. If after installing the gems manually on the server and the error persist, the last resort would be 
#### Deleting the shared bundle directory
This usually happens when a version of one of the libraries change. e.g. rails or rvm.

- SSH to the server
- Delete ruby gems: `rm -rf home/ubuntu/apps/UofMeme/shared/bundle/ruby/$VERSION_NUMBER_FOLDER`

On your local machine from the master branch: `git pull && cap production deploy`

##### Note: Possible memory outage
You may run out of memory while deploying. To fix this, create and enable a swap file on the droplet. _**Do not forget to delete it afterwards**_

```
// Create and enable swap file
$ sudo dd if=/dev/zero of=/swapfile bs=64M count=16 && sudo mkswap /swapfile && sudo swapon /swapfile
```

```
// Disable and delete swap file
$ sudo swapoff /swapfile && sudo rm /swapfile
```