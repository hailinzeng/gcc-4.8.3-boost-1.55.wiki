Welcome to the gcc-4.8.3-boost-1.55 wiki!

CentOS Dev env from zero.

    vim /etc/sysconfig/network-scripts/ifcfg-eth0 : auto connet

    vim /etc/inittab: boot text mode

    mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
    wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
    yum clean all
    yum makecache

    yum install dkms gcc gcc-c++ make bzip2 binutils patch libgomp glibc-headers glibc-devel gmp-devel mpfr-devel glibc-devel.i686 zsh git

    sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

    git clone https://github.com/hailinzeng/gcc-4.8.3-boost-1.55.git
    make


kernel-devel kernel-headers

