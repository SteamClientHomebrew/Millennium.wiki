## Windows

Millennium is intended, and is fully functioning on the Windows 10 (and greater) operating system. Development is focused on Windows.

## Linux

Millennium currently *does* support Linux, but its not in a place where it can be recommended by us as its still in heavy development
You can test this preview version by building Millennium from source. 

### Dependencies
- brotli
- cpr
- curl
- libevent
- libgit2
- libiconv
- libssh2
- libunistring
- openssl
- python
- zlib

### Tested Distrobutions
- Ubuntu Jammy 
- Arch 
- openSUSE

## Building from source

This guide is not perfect, and only provides a baseline guide on how to build. 
```ps
git clone --recursive https://github.com/SteamClientHomebrew/Millennium.git
cd Millennium
git checkout dev
git checkout 55194c4b

cmake -B build
cd build
make
```