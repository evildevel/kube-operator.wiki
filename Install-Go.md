```sh
$ cd ~/
$ wget https://storage.googleapis.com/golang/go1.12.linux-amd64.tar.gz
$ tar -xvf go1.12.linux-amd64.tar.gz
$ mkdir golib
$ export GOPATH=~/go
$ export GOROOT=~/golib
$ export PATH=$PATH:~/go/bin
$ export PATH=$PATH:~/golib/bin
```