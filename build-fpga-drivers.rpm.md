rpmdev-setuptree
mv /home/heat-admin/fpga-drivers.spec rpmbuild/SPECS/
mv /home/heat-admin/fpga-drivers.tgz rpmbuild/SOURCES/
rpmbuild -ba rpmbuild/SPECS/fpga-drivers.spec 