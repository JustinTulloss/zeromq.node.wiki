# Requirements
To install the package you will need libzmq and libpgm sources.
The easiest way to obtain them on debian/ubuntu systems is to use Chris Lea's PPA:
https://launchpad.net/~chris-lea/+archive/zeromq
```bash
sudo add-apt-repository ppa:chris-lea/zeromq
sudo add-apt-repository ppa:chris-lea/libpgm
sudo apt-get update
sudo apt-get install libzmq-dev
```

To list all available versions of libzmq-dev you can use the following command
```bash
apt-cache showpkg libzmq-dev
```
and install one of them using:
```bash
sudo apt-get install libzmq-dev=2.1.7-1~natty1
```

Also you'll probably need to install g++:
```bash
sudo apt-get install g++
```

# Installation of 2.x package
There's a npm package for version 2.x that you can install using
```bash
npm install zmq
```

# Installation of 3.x package
The npm package is significantly outdated. You can try installing master:
```bash
npm install 'git://github.com/JustinTulloss/zeromq.node.git'
```

# Installation on Windows
You can try installing this unmerged pull request:
<https://github.com/JustinTulloss/zeromq.node/pull/119>
```bash
npm install 'git://github.com/mscdex/zeromq.node.git'
```
Related issues:
 * <https://github.com/JustinTulloss/zeromq.node/issues/168>
 * <https://github.com/JustinTulloss/zeromq.node/pull/119>
 * <https://github.com/JustinTulloss/zeromq.node/issues/182>

# Installation on MacOS
In case you get an error 'Error: not found: make':
http://stackoverflow.com/questions/9329243/xcode-4-4-command-line-tools