# Navigate to the storage directory
cd /var/lib/vz/images/

# Download the Debian 12 cloud image
wget https://cdimage.debian.org/images/cloud/bookworm/latest/debian-12-genericcloud-amd64.qcow2

# Create a new VM with ID 8000
qm create 8000 --name "Debian-12-Cloud" --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0

# Import the downloaded disk to Proxmox storage (local-lvm)
qm importdisk 8000 debian-12-genericcloud-amd64.qcow2 local-lvm

# Attach the imported disk to the VM
qm set 8000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-8000-disk-0

# Set the boot options to use the new disk
qm set 8000 --boot c --bootdisk scsi0

# Add a cloud-init drive to the VM
qm set 8000 --ide2 local-lvm:cloudinit

# Configure cloud-init with username and password
qm set 8000 --ciuser root --cipassword voipdevops

# Set a static IP configuration for the VM
qm set 8000 --ipconfig0 ip=192.168.2.201/24,gw=192.168.2.1

# Start the VM
qm start 8000
