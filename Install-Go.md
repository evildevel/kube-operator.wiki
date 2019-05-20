* Linux 4.18.0-20-generic
* Ubuntu 18.04
```sh
$ wget https://storage.googleapis.com/golang/go1.12.linux-amd64.tar.gz
$ tar -xvf go1.12.linux-amd64.tar.gz
$ sudo mv go/ /usr/local
$ export PATH=$PATH:$(go env GOPATH)/bin
```