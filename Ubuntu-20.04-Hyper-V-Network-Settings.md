Enable host to guest and guest to host access with Internet

## Steps
1. Hyper-V set VM to Internal Switch
2. Host set Internet connected device to Share Internet to vEthernet (Internal Switch). 
This should set the Internal Switch's IP to 192.168.137.1
3. Set the guest network to manual by updating:
``` bash
sudo vim /etc/netplan/00-installer-config.yaml
```
Update file
```yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    eth0:
      dhcp4: false
      addresses:
        - 192.168.137.13/24
      gateway4: 192.168.137.1
      nameservers:
        addresses: [1.1.1.1,192.168.1.1]
  version: 2
```
4. Apply changes:
```bash
sudo netplan apply
```

## Additional notes
Enable IP forwarding in Windows 10

https://support.tetcos.com/support/solutions/articles/14000098272-how-to-enable-ip-forwarding-in-windows-to-perform-emulation-using-netsim-
