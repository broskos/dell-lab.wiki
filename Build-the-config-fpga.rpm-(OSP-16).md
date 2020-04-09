The config-fpga rpm contains: 
- igb_uio.ko compiled from DPDK on the current RT kernel
- a configuration script which loads the igb_uio driver for the FPGA PF creates 2 VFs per FPGA card and loads vfio-pci for the VFs
- a configuration tool that applies additional configs to the FPGA VFs
- a service for running the above

First we need to build DPDK on the Realtime compute node as described in the top section here:  
[Compiling DPDK](https://github.com/broskos/dell-lab/wiki/Compiling-DPDK)

Then we need to replace the igb_uio.ko file in the [config-fpga.tgz](https://github.com/broskos/dell-lab/blob/master/config-fpga/config-fpga.tgz) file.  

```
cd /home/heat-admin
wget https://github.com/broskos/dell-lab/raw/master/config-fpga/config-fpga.tgz
wget https://github.com/broskos/dell-lab/raw/master/config-fpga/config-fpga.spec
mkdir /home/heat-admin/config-fpga/
tar -xvzf config-fpga.tgz -C /home/heat-admin/config-fpga
# replace config-fpga/usr/local/lib/igb_uio.ko with the file from the compiled DPDK
cp /home/heat-admin/dpdk/x86_64-native-linux-gcc/build/kernel/linux/igb_uio/igb_uio.ko /home/heat-admin/config-fpga/usr/local/lib64/igb_uio.ko
# then recreate the config-fpga.tgz
cd /home/heat-admin/config-fpga
tar -cvzf /home/heat-admin/config-fpga.tgz .
```


Now we need to create the config-fpga rpm. 
Copy the updated config-fpga.tgz file and the [config-fpga.spec](https://github.com/broskos/dell-lab/blob/master/config-fpga/config-fpga.spec) to a RT compute node

### on the RT compute node:
```
cd /root
rpmdev-setuptree
mv /home/heat-admin/config-fpga.spec rpmbuild/SPECS/
mv /home/heat-admin/config-fpga.tgz rpmbuild/SOURCES/
rpmbuild -ba rpmbuild/SPECS/config-fpga.spec 
cp rpmbuild/RPMS/x86_64/config-fpga-2.0-1.el8.x86_64.rpm /home/heat-admin/
chown -R heat-admin /home/heat-admin
```

Now the config-fpga-1.0-1.el7.x86_64.rpm can be copied back to the undercloud server and is used by the script which creates the RT image here:  
https://github.com/broskos/dell-lab/blob/master/scripts/3.1-create-upload-rt-image.sh#L30