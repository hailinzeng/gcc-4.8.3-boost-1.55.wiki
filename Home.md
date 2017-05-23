Welcome to the gcc-4.8.3-boost-1.55 wiki!

CentOS Dev env from scratch.

# text mode for remote connection

    vim /etc/inittab  # set 3 to boot from text mode
    vim /etc/sysconfig/network-scripts/ifcfg-eth0  # auto connect when boot
    sudo usermod -aG wheel username # allow sudo
    visudo

# aliyun repo

    mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
    wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
    yum clean all
    yum makecache

# oh my zsh

    yum install zsh git
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

# gcc 4.8.3

    yum install gcc gcc-c++ make bzip2 binutils patch dkms libgomp glibc-headers glibc-devel glibc-devel.i686 gmp-devel mpfr-devel bison zlib-devel readline-devel sqlite-devel openssl openssl-devel tcl-devel tk-devel bzip2-devel glibc-static zlib-static
    git clone https://github.com/hailinzeng/gcc-4.8.3-boost-1.55.git
    make # may clean src folder and rebuild may times

    MY_GXX_HOME=~/gcc-4.8.3-boost-1.55/rtf
    export PATH=${MY_GXX_HOME}/bin:${PATH}
    export LD_LIBRARY_PATH=${MY_GXX_HOME}/lib:${MY_GXX_HOME}/lib64:${LD_LIBRARY_PATH}
    export LD_RUN_PATH=${MY_GXX_HOME}/lib:${MY_GXX_HOME}/lib64:${LD_LIBRARY_PATH}
    export CC=${MY_GXX_HOME}/bin/gcc
    export CXX=${MY_GXX_HOME}/bin/g++

# cmake 3.4 and ninja

    yum install gcc gcc-c++ make automake ncurses-devel git wget curl
    wget https://cmake.org/files/v3.8/cmake-3.8.1.tar.gz
    ./bootstrap
    gmake 
    sudo gmake install

    git clone git://github.com/ninja-build/ninja.git && cd ninja
    git checkout release
    cp ninja /usr/local/bin

# install python 3.5.2, pip  
https://danieleriksson.net/2017/02/08/how-to-install-latest-python-on-centos/

    wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tar.xz

# install pip virtualenv

    sudo /usr/local/bin/pip3.5 install virtualenv
    virtualenv env
    source env/bin/activate
    pip install argparse

=====
# install tmux
  https://gist.github.com/rothgar/cecfbd74597cc35a6018

    wget https://github.com/libevent/libevent/releases/download/release-2.1.8-stable/libevent-2.1.8-stable.tar.gz
    tar -zxvf libevent-2.1.8-stable.tar.gz
    ./configure --prefix=/usr/local