```
yum install -y epel-release
yum install -y gcc gcc-c++ cmake make autoconf automake libxml2 libxml2-devel \
json-c-devel boost ncurses ncurses-devel ncurses-libs boost-devel \
libuuid libuuid-devel python2-jsonschema doxygen hwloc-devel libpng12 rsync python2-pip
pip install intelhex
scp -r root@192.168.2.94:/root/opae .
cd opae
yum localinstall -y opae*
ldconfig
```