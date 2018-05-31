## NVIDIA Driver Installation in Centos
### 1 Verify whether the nvidia driver is installed or not  
> \# nvidia-smi  

### 2 Query your type of GPU
> \# lspci | grep -i VGA

### 3 Download driver from nvidia website
![avatar](https://github.com/linlinge/note-for-openstack/blob/master/1.png)

### 4 Disable the Nouveau kernel driver  
#### 4.1 edit /etc/modprobe.d/blacklist-nouveau.conf  
add this text into this file  
> blacklist nouveau  
> options nouveau modeset=0  
#### 4.2 regenerate kernel initramfs  
> \# cp /boot/initrd-$(uname -r).img /boot/initrd-$(uname -r).img.bak  
> \# mkinitrd -f -v /boot/initrd-$(uname -r).img $(uname -r)  

e.g mkinitrd -f -v /boot/initrd-2.6.18-348.2.1.el5.img 2.6.18-348.2.1.el5  

#### 4.3 reboot system
### 5 chmod for nvidia driver
### 6 install nvidia driver
