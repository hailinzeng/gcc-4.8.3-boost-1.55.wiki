Welcome to the gcc-4.8.3-boost-1.55 wiki!

    yum install dkms gcc gcc-c++ make bzip2 binutils patch libgomp glibc-headers glibc-devel gmp-devel mpfr-devel glibc-devel.i686

kernel-devel kernel-headers

mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo

yum clean all
yum makecache