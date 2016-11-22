```
#! /bin/sh

MULLE_BUILD_VERSION=0.10.5
MULLE_BOOTSTRAP_VERSION=2.5.0
MULLE_CLANG_VERSION=3.9.0
DIST=trusty-amd64 # xenial-amd64 also available


# get mulle-clang first, if this fails you don't need to wait so long
curl -O -L "http://download.codeon.de/bottles/mulle-clang-${MULLE_CLANG_VERSION}-${DIST}.deb"
dpkg --install "mulle-clang-${MULLE_CLANG_VERSION}-${DIST}.deb"

# depressing: cmake on debian is too old and add-apt-repository requires python and a lot of crap
# from software-properties-common
apt-get update
apt-get upgrade
apt-get install software-properties-common

#
# curl to grab stuff
# git is needed by mulle-bootstrap
# cmake is needed by mulle-bootstrap
# build-essential is needed (?) by mulle-clang
#
add-apt-repository -y ppa:george-edison55/cmake-3.x
apt-get update
apt-get install curl git build-essential cmake

# get mulle-bootstrap
curl -O -L "https://github.com/mulle-nat/mulle-bootstrap/archive/${MULLE_BOOTSTRAP_VERSION}.tar.gz"
tar xfz "${MULLE_BOOTSTRAP_VERSION}.tar.gz"
( cd mulle-bootstrap-${MULLE_BOOTSTRAP_VERSION}/ ; ./install.sh /usr )

# get mulle-build
curl -O -L "https://github.com/mulle-nat/mulle-build/archive/${MULLE_BUILD_VERSION}.tar.gz"
tar xfz "${MULLE_BUILD_VERSION}.tar.gz"
( cd "mulle-build-${MULLE_BUILD_VERSION}" ; ./install.sh /usr )

# build mulle-objc libraries
mulle-install --prefix /usr --branch release https://github.com/mulle-objc/mulleobjc
```
