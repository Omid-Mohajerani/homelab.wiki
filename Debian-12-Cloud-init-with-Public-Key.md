```
cd /var/lib/vz/images/
wget https://cdimage.debian.org/images/cloud/bookworm/latest/debian-12-genericcloud-amd64.qcow2
qm create 9000 --name "Debian-12-SSH" --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0
qm importdisk 9000 debian-12-genericcloud-amd64.qcow2 local-lvm
qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-0
qm set 9000 --boot c --bootdisk scsi0
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --sshkey /var/lib/vz/images/id_rsa.pub
qm set 9000 --ciuser root --cipassword "securepassword" --ipconfig0 ip=192.168.2.202/24,gw=192.168.2.1
qm start 9000
```