Welcome to the docker-netbootxyz wiki!


To PXE boot from netboot.xyz, you'll need a DHCP server on your network that can provide the necessary information for the boot process, including the IP address of the TFTP server and the boot file name. Netboot.xyz itself does not provide a DHCP server; it relies on an existing one to configure the PXE boot process

Here's a breakdown of how to configure your DHCP server:
1. DHCP Server Configuration:
next-server: This DHCP option specifies the IP address of the TFTP server that hosts the netboot.xyz bootloader files. 
filename: This DHCP option specifies the name of the boot file that the iPXE bootloader will load (e.g., netboot.xyz.efi or netboot.xyz.lkrn). 
2. Choosing a Bootloader:
Download the appropriate bootloader from [netboot.xyz's downloads page](https://netboot.xyz/downloads/). 
For legacy mode BIOS, use the netboot.xyz.lkrn file. For EFI mode BIOS, use netboot.xyz.efi. 
3. PXE Boot:
When your computer starts, it will attempt to DHCP, and if the DHCP server is correctly configured, it will receive the necessary information to boot from the TFTP server hosted by netboot.xyz. 
You may need to enter the BIOS/UEFI setup to enable network booting and set the boot order to network.