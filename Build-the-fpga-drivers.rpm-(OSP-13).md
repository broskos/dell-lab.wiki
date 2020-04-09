The fpga-drivers rpm contains: 
- igb_uio.ko compiled from DPDK on the current RT kernel
- a configuration script which loads the igb_uio driver for the FPGA PF creates 2 VFs per FPGA card and loads vfio-pci for the VFs
- a configuration tool that applies additional configs to the FPGA VFs
- a service for running the above

First we need to build DPDK on the Realtime compute node as described in the top section here:  
[Compiling DPDK](https://github.com/broskos/dell-lab/wiki/Compiling-DPDK)

Then we need to replace the igb_uio.ko file in the [fpga-drivers.tgz](https://github.com/broskos/dell-lab/blob/master/fpga-drivers/fpga-drivers.tgz) file.  

```
cd /home/heat-admin
wget https://github.com/broskos/dell-lab/raw/master/fpga-drivers/fpga-drivers.tgz
wget https://github.com/broskos/dell-lab/raw/master/fpga-drivers/fpga-drivers.spec
mkdir /home/heat-admin/fpga-drivers/
tar -xvzf fpga-drivers.tgz -C /home/heat-admin/fpga-drivers
# replace fpga-drivers/usr/local/lib/igb_uio.ko with the file from the compiled DPDK
cp /home/heat-admin/dpdk/x86_64-native-linux-gcc/build/kernel/linux/igb_uio/igb_uio.ko /home/heat-admin/fpga-drivers/usr/local/lib/igb_uio.ko
# then recreate the fpga-drivers.tgz
cd /home/heat-admin/fpga-drivers
tar -cvzf /home/heat-admin/fpga-drivers.tgz .
```


Now we need to create the fpga-drivers rpm. 
Copy the updated fpga-drivers.tgz file and the [fpga-drivers.spec](https://github.com/broskos/dell-lab/blob/master/fpga-drivers/fpga-drivers.spec) to a RT compute node

### on the RT compute node:
```
cd /root
rpmdev-setuptree
mv /home/heat-admin/fpga-drivers.spec rpmbuild/SPECS/
mv /home/heat-admin/fpga-drivers.tgz rpmbuild/SOURCES/
rpmbuild -ba rpmbuild/SPECS/fpga-drivers.spec 
cp rpmbuild/RPMS/x86_64/fpga-drivers-1.0-1.el7.x86_64.rpm /home/heat-admin/
chown -R heat-admin /home/heat-admin
```

Now the fpga-drivers-1.0-1.el7.x86_64.rpm can be copied back to the undercloud server and is used by the script which creates the RT image here:  
https://github.com/broskos/dell-lab/blob/master/scripts/3.1-create-upload-rt-image.sh#L30