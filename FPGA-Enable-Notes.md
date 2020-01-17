```
#!/bin/sh -e

script=$0
num_vf=$1

vendor_id=1172
pf_device_id=5052
vf_device_id=5050

if [[ ! ${num_vf} -gt 0 ]]; then
    echo "Please enter an integer greater than 0"
    exit 1
fi

num_fpga=$(lspci -d ${vendor_id}:${pf_device_id} | wc -l)
if [[ ${num_fpga} -eq 0 ]]; then
    echo "No Intel FPGA N3000 card found"
    exit 2
fi

if [[ $(lspci -d ${vendor_id}:${vf_device_id} | wc -l) -eq $(expr ${num_fpga} \* ${num_vf}) ]]; then
    echo "All VFs already created"
    exit 0
fi

modprobe uio
modprobe igb_uio
echo "${vendor_id} ${pf_device_id}" > /sys/bus/pci/drivers/igb_uio/new_id
cd $(dirname ${script})
./config_bbdev FPGA -c fpga_config.cfg -a -f ${num_vf}
modprobe vfio-pci
echo "${vendor_id} ${vf_device_id}" > /sys/bus/pci/drivers/vfio-pci/new_id
if [[ $(lspci -d ${vendor_id}:${vf_device_id} | wc -l) -ne $(expr ${num_fpga} \* ${num_vf}) ]]; then
    echo "Error creating expected number of VFs"
    exit 3
fi
echo "Successfully created all VFs"
exit 0
```