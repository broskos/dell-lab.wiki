The config-fpga rpm contains: 
- a configuration script which binds the pci-pf-stub driver to the FPGA PF and creates 2 VFs per FPGA card and binds vfio-pci for the VFs
- a  configuration tool that applies additional configs to the FPGA VFs (config_bbdev)
- a service for running the above

It shouldn't really be necessary to rebuild this rpm as it has very little dependency on the underlying system, or the RT compute node.  However, if it is necessary for some reason, these notes may be useful.

The config-fpga.tgz file contains a patched config_bbdev which was created with this process [patched config_bbdev](https://github.com/broskos/dell-lab/wiki/Create-patched-config_bbdev-and-for-OSP-16):

```
cd /home/heat-admin
wget https://github.com/broskos/dell-lab/raw/master/config-fpga/config-fpga.tgz
wget https://github.com/broskos/dell-lab/raw/master/config-fpga/config-fpga.spec
mkdir /home/heat-admin/config-fpga/
tar -xvzf config-fpga.tgz -C /home/heat-admin/config-fpga
# fix or add whatever you are needing the rebuild for
# then recreate the config-fpga.tgz
cd /home/heat-admin/config-fpga
tar -cvzf /home/heat-admin/config-fpga.tgz .
```


Now we need to create the config-fpga rpm. 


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