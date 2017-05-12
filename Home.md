Welcome to the gcc-4.8.3-boost-1.55 wiki!

CentOS Dev env from zero.

# text mode

    vim /etc/sysconfig/network-scripts/ifcfg-eth0 : auto connet
    vim /etc/inittab: boot text mode
    sudo usermod -aG wheel username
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

    yum install dkms gcc gcc-c++ make bzip2 binutils patch libgomp glibc-headers glibc-devel gmp-devel mpfr-devel glibc-devel.i686 bison zlib-devel readline-devel sqlite-devel openssl openssl-devel tcl-devel tk-devel bzip2-devel
    git clone https://github.com/hailinzeng/gcc-4.8.3-boost-1.55.git
    make

    yum install boost-devel
    yum install glibc-static zlib-static

    MY_GXX_HOME=~/gcc-4.8.3-boost-1.55/rtf
    export PATH=${MY_GXX_HOME}/bin:${PATH}
    export LD_LIBRARY_PATH=${MY_GXX_HOME}/lib:${MY_GXX_HOME}/lib64:${LD_LIBRARY_PATH}
    export LD_RUN_PATH=${MY_GXX_HOME}/lib:${MY_GXX_HOME}/lib64:${LD_LIBRARY_PATH}
    export CC=${MY_GXX_HOME}/bin/gcc
    export CXX=${MY_GXX_HOME}/bin/g++



# cmake

    yum install -y gcc gcc-c++ make automake ncurses-devel git wget curl
    wget https://cmake.org/files/v3.8/cmake-3.8.1.tar.gz
    ./bootstrap
    gmake 
    sudo gmake install

    $ git clone git://github.com/ninja-build/ninja.git && cd ninja
    $ git checkout release


# virtualbox

    kernel-devel kernel-headers

