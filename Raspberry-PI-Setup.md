_It is assumed that the distribution is raspbian wheezy. This page describes how to install the python3 libraries required for squirt gun to work._

##### Libraries to be installed:
* python-zmq (messaging library required by async_zmq)
* scipy (scientific math calcs)
* numpy (fast number cruncher)
* pillow (image proc library)
* pycapnp (serialization library for creating clean, efficient messages for IPC)

We are going to borrow the packages we need from raspbian distribution jessie, which already has all the necessary libraries.

1. sudo vim /etc/apt/sources.list
2. Insert this line at the end: **deb http://archive.raspbian.org/raspbian/ jessie main**
3. sudo apt-get update
4. sudo apt-get install python3 python3-pip
5. sudo apt-get install python3-scipy python3-numpy
6. Go to https://jparyani.github.io/pycapnp/install.html and follow instructions to install the latest capnp C++ library. Then follow it up with pip install, don't forget 'sudo' in front of pip commands. Super user access is necessary because pip ends up writing to something like /usr/local/..., and lacks the necessary permissions.
7. sudo apt-get install python3-zmq
8. apt-get install libjpeg-dev zlib1g-dev libpng12-dev
9. **Must run previous command before this one:** sudo pip3 install pillow
