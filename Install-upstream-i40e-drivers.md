Closely follow the RH documentation to create a realtime version of the overcloud-full image:
https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/13/html/advanced_overcloud_customization/realtime-compute

Deploy a compute node with the new RT image, then build an RPM for the Intel drivers on that RT compute node.  This will ensure the RPM is built for the correct kernel.

Once the RT compute node is deployed, ensure the rhel-7-server-nfv-rpms repo is present and enabled.  

Next, Install RT kernel headers:
```
# yum install kernel-devel kernel-rt-devel gcc -y

Fetch i40e drivers from intel, on the RT compute node:
# curl -o i40e-2.10.19.30.tar.gz   https://downloadcenter.intel.com/downloads/eula/24411/Intel-Network-Adapter-Driver-for-PCIe-40-Gigabit-Ethernet-Network-Connections-Under-Linux-?httpDown=https%3A%2F%2Fdownloadmirror.intel.com%2F24411%2Feng%2Fi40e-2.10.19.30.tar.gz

Then build the RPM
# rpmbuild -tb i40e-2.10.19.30.tar.gz
Now this rpm can be installed on any RT compute node without the need for any repos, it doesn’t have any dependencies:
# yum localinstall -y i40e*.rpm

Then reboot to allow the kernel to enumerate the interfaces:
# reboot

And test with
# sudo lshw -class network -businfo |grep FPGA
pci@0000:88:00.0  p5p1        network        Ethernet Controller XXV710 Intel(R) FPGA Programmable Acceleration Card N30
pci@0000:88:00.1  p5p2        network        Ethernet Controller XXV710 Intel(R) FPGA Programmable Acceleration Card N30
pci@0000:8c:00.0  p5p3        network        Ethernet Controller XXV710 Intel(R) FPGA Programmable Acceleration Card N30
pci@0000:8c:00.1  p5p4        network        Ethernet Controller XXV710 Intel(R) FPGA Programmable Acceleration Card N30

```

Once the rpm is built for the correct kernel, the package can be staged on the overcloud-realtime-compute image and then installed at first boot.  [Example](https://github.com/broskos/dell-lab/blob/master/scripts/3.1-create-upload-rt-image.sh#L25)

# NOTES: 
1) Attempts to pre-install the rpm on the image as one would normally do cause the RPM to be installed, but the system still loads the old RHEL provided i40e module after deployment, this is a problem.. To resolve the custom i40e rpm must be removed, then re-installed and the compute node rebooted.  The method demonstrated in the example is a work around for this issue.

2) The RPM must be rebuilt and reinstalled after any kernel update/change.

3) The custom RPM should not be needed for RHEL 7.8/8.2