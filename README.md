## NVIDIA GPU Pass-through Setup for Proxmox + Docker

### Environment

- **Host:** Proxmox
- **VM:** Ubuntu 24.04.3 LTS
- **GPU:** NVIDIA T1000 8GB
- **Use case:** Hardware trans-coding via Docker

---
# Proxmox Host Setup

### Requirements

- IOMMU enabled
- GPU bound to VFIO
- **NO NVIDIA drivers on host**

#### Verify VFIO is working

```
lsmod | grep vfio
```

```
lspci -k | grep -a 3 -i nvidia
```

 Expected:
 ```
Kernel driver in use: vfio-pci
 ```

-----
### VM Configuration

VM must have:
```
balloon: 0
machine: q35
hostpci0: 0000:04:00,pcie=1
```
 Add if needed:
 ```
 qm set </VMID> -hostpci0 0000:04:00,pcie=1
 ```

To verify:
 ```
qm config </VMID>
 ```
---

### Ubuntu VM Setup

**1. Install NVIDIA Driver**

```
sudo apt update
sudo apt install nvidia-driver-535 -y
sudo reboot
```

**2. Verify drivers**

```
nvidia-smi
```

Expected:
* GPU: NVIDIA T1000 8GB
* No errors
* Temperature visible  

**3. Install NVIDIA Container Toolkit**
 Add NVIDIA GPG key
 
```
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
```

Add repository

```
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

Ubuntu 24.04 fix

```
sudo sed -i 's/ubuntu18.04/ubuntu24.04/g; s/ubuntu20.04/ubuntu24.04/g; s/ubuntu22.04/ubuntu24.04/g' /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

Install Toolkit 

```
sudo apt update
sudo apt install nvidia-container-toolkit -y
```

Configure Docker runtime
```
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

**4. Verify Docker GPU Access**

```
docker run --rm --gpus all \  
nvidia/cuda:12.2.0-base-ubuntu22.04 nvidia-smi

```
Should show T1000 8GB ✅
