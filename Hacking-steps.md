# table of content
* [build](#build)

# build
* download systemtap 4.0
```
wget 'https://sourceware.org/systemtap/ftp/releases/systemtap-4.0.tar.gz' -O ~/systemtap-4.0.tar.gz
```

* untar to a src dir
```
cd ~
tar -xzf systemtap-4.0.tar.gz
```

* make a seperate dir to build systemtap
```
mkdir ~/systemtap-4.0-build
cd ~/systemtap-4.0-build
```

* generate Makefile
```
~/systemtap-4.0/configure --srcdir=~/systemtap-4.0 --prefix=~/systemtap-4.0-build
```
