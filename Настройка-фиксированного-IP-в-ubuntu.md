`sudo nano /etc/netplan/00-installer-config.yaml`  

Пример:


# This is the network config written by 'subiquity'
`
network:
  ethernets:
    ens160:
      #dhcp4: true
      addresses:
        - 192.168.11.119/24
      gateway4: 192.168.11.254
      nameservers:
        addresses: [192.168.11.254, 8.8.4.4, 8.8.8.8]
      optional: true
  version: 2
  renderer: networkd

`

