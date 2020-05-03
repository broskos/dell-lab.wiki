## from an OSP deployed RT compute host, subscribe to satellite, then manually enable these two repos:
subscription-manager repos --enable rhel-8-for-x86_64-nfv-rpms --enable codeready-builder-for-rhel-8-x86_64-rpms

dnf groupinstall -y "Development Tools"  
dnf install -y numactl-devel kernel-rt-devel elfutils-libelf-devel meson

obtain flexran-19-10-tar.gz from here:
https://drive.google.com/drive/u/0/folders/1NT2rxvOXueDgZZsgweh7Lxgdaaa6zcRS
  
```
tar -xvf flexran-19-10-tar.gz
mkdir flexran-src
./extract.sh
enter flexran-src when prompted for location
# quit readme and accept license - you have to hit Y Enter (several times)
```
## Build inih library
```
git clone https://github.com/benhoyt/inih
cd inih
git checkout r48
meson builddir && cd builddir
ninja
ninja test
cd ..
ninja -C builddir install
```
## Update and rebuild config_bbdev
```
cd  
/root/flexran-src/misc/bbdev_config_service  
sed -i 's/#define MAX_VFS_FILE "max_vfs"/#define MAX_VFS_FILE "sriov_numvfs"/g' config_app.c  
make  
```
