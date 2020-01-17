# Build DPDK
```
yum groupinstall "Development Tools"  
yum install numctl-devel kernel-rt-headers  
git clone git@github.com:DPDK/dpdk.git  
cd dpdk/  
make install T=x86_64-native-linuxapp-gcc  
```
## install igb_uio.ko mod and configure VFs
```
insmod ./x86_64-native-linuxapp-gcc/build/kernel/linux/igb_uio/igb_uio.ko
### I don't think the first 2 are needed, just the echo 2 > ...
echo 1 > /sys/bus/pci/devices/0000\:b3\:00.0/max_vfs
echo 1 > /sys/bus/pci/devices/0000\:8e\:00.0/max_vfs
echo 2 > /sys/bus/pci/devices/0000\:b7\:00.0/max_vfs

lspci -vd1172:5050
```