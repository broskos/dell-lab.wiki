# Build DPDK
```
yum groupinstall -y "Development Tools"  
yum install -y numactl-devel kernel-rt-devel
GIT_SSL_NO_VERIFY=true git clone git@github.com:DPDK/dpdk.git  
cd dpdk/  
make install T=x86_64-native-linuxapp-gcc  DESTDIR=install
```
## install igb_uio.ko mod and configure VFs
```
cd /home/heat-admin/dpdk
modprobe uio
insmod ./x86_64-native-linuxapp-gcc/build/kernel/linux/igb_uio/igb_uio.ko
echo 2 > /sys/bus/pci/devices/0000\:b7\:00.0/max_vfs

lspci -vd1172:5050
```