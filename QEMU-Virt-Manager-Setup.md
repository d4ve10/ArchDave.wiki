## Install following packages
```bash
sudo pacman -S --needed qemu virt-manager virt-viewer dnsmasq dmidecode vde2 bridge-utils openbsd-netcat
```
## Enable normal user account to use KVM
Add your user to the `libvirt` group
```bash
sudo usermod -aG libvirt $(whoami)
```
## Start and enable the libvirtd service
```bash
sudo systemctl enable --now libvirtd.service
```
Check the status of the service, there shouldn't be any errors
```bash
sudo systemctl status libvirtd.service
```
## Network Setup
See if the network is active
```bash
sudo virsh net-list --all
```
If it's inactive, start the network
```bash
sudo virsh net-start default
```
Start the network on boot
```bash
sudo virsh net-autostart default
```


