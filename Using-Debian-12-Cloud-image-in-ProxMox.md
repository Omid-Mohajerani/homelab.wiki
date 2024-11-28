
# Proxmox VM Setup for Debian 12 Cloud Image (VM ID: 8000)

This document provides the commands used to create and configure a Proxmox VM with ID `8000` using the Debian 12 cloud image.

---

## **Commands Used**

### **Step 1: Navigate to Storage Directory**
```bash
cd /var/lib/vz/images/
```

### **Step 2: Download the Debian 12 Cloud Image**
```bash
wget https://cdimage.debian.org/images/cloud/bookworm/latest/debian-12-genericcloud-amd64.qcow2
```

### **Step 3: Create a New VM**
```bash
qm create 8000 --name "Debian-12-Cloud" --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0
```

### **Step 4: Import the Disk to Proxmox Storage**
```bash
qm importdisk 8000 debian-12-genericcloud-amd64.qcow2 local-lvm
```

### **Step 5: Attach the Imported Disk to the VM**
```bash
qm set 8000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-8000-disk-0
```

### **Step 6: Set Boot Options**
```bash
qm set 8000 --boot c --bootdisk scsi0
```

### **Step 7: Add Cloud-Init Drive**
```bash
qm set 8000 --ide2 local-lvm:cloudinit
```

### **Step 8: Configure Cloud-Init**
- Set the username and password:
```bash
qm set 8000 --ciuser root --cipassword voipdevops
```

- Set the static IP configuration:
```bash
qm set 8000 --ipconfig0 ip=192.168.2.201/24,gw=192.168.2.1
```

### **Step 9: Start the VM**
```bash
qm start 8000
```

---

## **Summary**
- The VM was successfully configured with the Debian 12 cloud image.
- Cloud-Init was used to set user credentials and static IP configuration.
- The VM is now running with ID `8000`.

---

You can use this summary to recreate the steps or share the setup process.
