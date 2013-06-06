UI vesamenu.c32
PROMPT 0
MENU TITLE Free Geek Twin Cities
MENU BACKGROUND fgtc.jpg
MENU ROWS 10
menu msgcolor #ff000000 #00000000 none
menu color title 0 #ff0090f0 #00000000 none
menu color sel 0 #ff000000 #bbaa9999 all
menu color cmdmark 0 #ff000000 #00000000 none
menu color cmdline 0 #ff000000 #00000000 none
menu color msg01 0 #ff000000 #00000000 none
menu color timeout_msg 0 #c00090f0 #00000000 none
menu color timeout 0 #c00090f0 #00000000 none
menu color unsel 0 #ff000000 #00ffffff none
menu timeoutrow 17
menu cmdlinerow 18
menu tabmsg
TIMEOUT 50 
DEFAULT memtest

## Memtest86
label memtest
    menu label Memtest
    kernel memtest/memtest

## Better Shredder
label shred
    menu label FGTC Better Shredder
    kernel shredder/vmlinuz
    append initrd=shredder/shredder.img acpi=off

## DBAN
label dban
    menu label DBAN
    kernel dban/dban.bzi 
    append nuke="dwipe --autonuke --method quick" silent

## Ubuntu
label ubuntu
    menu label Ubuntu 
    kernel ubuntu/vmlinuz
    append boot=casper netboot=nfs nfsroot=192.168.45.1:/tftpboot/ubuntu/iso initrd=ubuntu/initrd.lz

## CD burners
label burncd-ubuntu
    menu label Burn Ubuntu CD
    kernel cdburner/vmlinuz
    append initrd=cdburner/cdburner-ubuntu.img acpi=off

label burncd-shredder
    menu label Burn FGTC Better Shredder CD
    kernel cdburner/vmlinuz
    append initrd=cdburner/cdburner-shredder.img acpi=off

label burncd-ipxe
    menu label Burn iPXE boot CD
    kernel cdburner/vmlinuz
    append initrd=cdburner/cdburner-ipxe.img acpi=off

## Hardware Detection Tool from syslinux - goes right into menu version
label hdt 
    menu label Hardware Detection Tool
    com32 hdt/hdt.c32 
    append modules_alias=hdt/modules.ali modules_pcimap=hdt/modules.pci pciids=hdt/pci.ids

label hdt_dump
    menu label Print hardware specs
    com32 hdt/hdt.c32
    append modules_alias=hdt/modules.ali modules_pcimap=hdt/modules.pci pciids=hdt/pci.ids dump_path=/hwdumps auto='dump; reboot;'