First we need to build DPDK on the Realtime compute node as described here:  
[Compiling DPDK](https://github.com/broskos/dell-lab/wiki/Compiling-DPDK)

```
on the RT compute node:
cd /root
rpmdev-setuptree
mv /home/heat-admin/fpga-drivers.spec rpmbuild/SPECS/
mv /home/heat-admin/fpga-drivers.tgz rpmbuild/SOURCES/
rpmbuild -ba rpmbuild/SPECS/fpga-drivers.spec 
cp rpmbuild/RPMS/x86_64/fpga-drivers-1.0-1.el7.x86_64.rpm /home/heat-admin/
chown -R heat-admin /home/heat-admin
```