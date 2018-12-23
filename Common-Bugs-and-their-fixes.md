## Bootstrap::VERSION had already been initialized warning
To fix this warning , locate this dir on your vagrant machine ```/home/vagrant/.rvm/gems/ruby-2.4.1/gems/bootstrap-4.1.3/lib/bootstrap/version.rb  ```

To locate the dir use the following steps:
```sh
$ cd cd  /home/vagrant/.rvm/gems/ruby-2.4.1/gems/bootstrap-4.1.3/lib/bootstrap/
$ vim version.rb 
```
Once in the source code of ```version.rb```
replace the code with the following:
```sh
module Bootstrap
 VERSION ||='4.1.3'
 BOOTSTRAP_SHA||='3b558734382ce58b51e5fc676453bfd53bba9201'
end
```
Then save and exit:
```sh
$ ESC :X 
```
