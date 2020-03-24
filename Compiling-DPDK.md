# Build DPDK
```
yum groupinstall -y "Development Tools"  
yum install -y numactl-devel kernel-rt-devel elfutils-libelf-devel
git clone https://github.com/DPDK/dpdk.git 
cd dpdk/  
git checkout v19.11
make install T=x86_64-native-linux-gcc DESTDIR=install
```
## Manually install igb_uio.ko mod and configure VFs
```
cd /home/heat-admin/dpdk
modprobe uio
insmod ./x86_64-native-linux-gcc/build/kernel/linux/igb_uio/igb_uio.ko
echo 2 > /sys/bus/pci/devices/0000\:b7\:00.0/max_vfs

lspci -vd1172:5050
```