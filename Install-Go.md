* Linux 4.18.0-20-generic
* Ubuntu 18.04
```sh
$ wget https://storage.googleapis.com/golang/go1.12.linux-amd64.tar.gz
$ tar -xvf go1.12.linux-amd64.tar.gz
$ mv go/ /usr/local
$ export PATH=$PATH:$(go env GOPATH)/bin
```