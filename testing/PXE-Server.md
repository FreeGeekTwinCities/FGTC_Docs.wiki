In the Test room, we have a CentOS 5 server that enables booting machines over the network using pxelinux. All the RAM testing systems on the wall boot memtest86 from the PXE server. Likewise, the DBAN machines boot DBAN from the PXE server. Most computers have a network boot option, although it may be necessary to go into the BIOS to enable it. For those that don't, booting from the [iPXE boot CD](http://boot.ipxe.org/ipxe.iso) will achieve the same effect.

[See a video of how we use the PXE server](http://www.youtube.com/watch?v=qloV-NTqMnM). 

# Setting up the PXE boot server

* To setup the pxelinux server, download [syslinux](http://www.syslinux.org/), and read the instructions in doc/pxelinux.txt. While most distros include syslinux, the version they have tends to be rather dated, so it's best to get the latest version from the syslinux website.
* Install the tftp-server, dhcp and xinetd packages from the repo (via yum, in this case):
* Enable /etc/xinetd.d/tftp (it's disabled by default) and (re-)start xinetd.
* Create the /tftpboot and /tftpboot/pxelinux.cfg directories.
* From the syslinux tar file, copy pxelinux.0 and vesamenu.c32, to /tftpboot/.
* Copy fgtc.jpg, or whatever graphic you want to use for the menu background, to /tftpboot/.
* Create the [/tftpboot/pxelinux.cfg/default](testing/pxelinux.cfg) file. This creates the menu that the PXE clients display. I'm not consistent about the using all upper or lower case for the various menu options; sue me:
* Notice that the menu defaults to memtest (specified in the first section). For systems that are dedicated to specific tasks, such as running memtest or DBAN, you should create a different menu file that defaults to that machine's task. To do so, copy the default file to a file whose name is 01- followed by the MAC address of the machine that will use it. For example, if the MAC address of a system dedicated to running DBAN is 88:99:AA:BB:CC:DD, copy default to 01-88-99-aa-bb-cc-dd; then edit 01-88-99-aa-bb-cc-dd, and change the DEFAULT to DBAN, and perhaps reduce TIMEOUT to 30 (3 seconds). This way, those machines will automatically load their assigned OS/utility, but will still briefly display the menu in case you want to run something else. This also allows setting the TIMEOUT to a larger number in the default file, making it easier for human interaction, without adding unnecessary waiting time for the dedicated systems.

# Setting up the menu choices

For the steps below, the address of the PXE server is 192.168.45.1.

## DSL

    You must use an older version of DSL which still used linux24 for its kernel and minirt24.gz for its initrd. Actually, all versions seem to use these file names. Was able to get version 4.4.9 (?) running at FGTC.

## Ubuntu

    yum install nfs-utils
    Copy Ubuntu ISO onto server and mount it (-o loop) under /tftpboot/ubuntu/iso.
    Add /tftpboot/ubuntu/iso 192.168.0.0/255.255.255.0(async,no_root_squash,no_subtree_check,ro) to /etc/exports. Specify the subnet to which it's being exported. When I initially tried to specify 0.0.0.0/255.255.255.0 it did not work. Run exportfs -a.
    Copy the files specified in default to /tftpboot/ubuntu.
    Make sure iptables is off or add the rules necessary for NFS exporting to work. For the source address, I used 192.168.0.0/24 instead of the 192.168.0.10 mentioned in the article.

To do: Figure out how to boot over http instead of tftp.

## gParted

    * Install apache.
*     Open port 80 in iptables.
*     Mount gParted ISO: sudo mount -o loop gparted.iso /mnt
*     sudo mkdir /tftpboot/gparted
*     cp /mnt/live/{vmlinuz,initrd.img} /tftpboot/gparted/
*     cp /mnt/live/filesystem.squashfs /var/www/html/gparted/
*     Instructions from the gParted project at http://gparted.sourceforge.net/livepxe.php

## Net booting PPC Macs

    This is just a means for booting DBAN on the Macs to make wiping the disk easy, before we recycle the whole machine (because they're really old; a pity, really).
    While the Macs can netboot, it is a semi-manual process. It cannot be made automatic because the starting point for net/PXE booting is the 'filename gpxe' setting in /etc/dhcpd.conf. To netboot Macs, this must be set to 'filename yaboot', but doing so would break PXE booting for the x86 machines which need 'filename gpxe' or similar.
*     Copy yaboot to /tftpboot.
*     sudo mkdir /tftpboot/ppc-dban
*     Copy PPC version of DBAN to /tftpboot/ppc-dban/.
*     Create /tftpboot/yaboot.conf:

init-message = "\nDBAN\n\n"
timeout=0
default=dban

image=ppc-dban/dban
  label=dban
  append nuke="dwipe --autonuke --method quick"

    Turn on Mac, press & hold option-command-o-f (four keys, aka cmd+option+o+f) to bring up the openfirmware prompt.
    At prompt type

boot enet:192.168.45.1,yaboot

    See http://wiki.ppckernel.org/w/Mac_Netboot for info about netbooting a Debian installer.

CD Burner

    The CD burners each use a custom-built initramfs which NFS mounts the directory on the PXE server that contains the ISOs, and then uses cdrecord to detect the writeable drive and to burn the respective ISO to the CD.
    Put all the ISOs into a directory, e.g., /isos, then use NFS to export that directory.
    NFS mount syntax for use on client:

mount -t nfs -o rsize=1024,wsize=1024,nolock 192.168.45.1:/isos /mnt

    cdrecord syntax for locating CD-RW drive:

cdrecord dev=ATAPI -scanbus

    If the return code ($?) from the above is zero, then use this to put the device, e.g., '0,0,0', into a variable:

burner=$(cdrecord dev=ATAPI -scanbus | egrep “0,[0-7],0” |awk '$3 !~ /\*/ {print $1}')

    Then use this to burn the ISO:

cdrecord dev=ATAPI:$burner -eject /mnt/ubuntu-10.04-desktop-i386.iso
Printing Hardware Specs

One of our favorite utilities we've created on the PXE server is the “Print Hardware Specs” selection which, as the name suggests, prints out a nicely formatted sheet, complete with our FGTC logo, address, etc., showing the client machine's hardware specs. This is made possible by the great work of our friends at the Hardware Detection Tool (HDT) project. HDT is a terrific diagnostic tool that displays all sorts details about a machine's components in a nice menu (which we also make available on our PXE menu). But it can also be run as a single command in which it dumps the data back onto the PXE server. A script takes that data, and using a form created in OpenOffice.org so it's easy to modify, replaces “tags” in the fields with values taken from the HDT dump, and then prints. Below are the steps for setting this up. A short overview:

    HDT is configured to be called in command line mode, and to place its output onto the tftp server (that is, the PXE server).
    On the tftp server, a script, called print-specs, is called once per minute, via cron, to look in the directory where HDT places its output files.
    If a file is found, print-specs decompresses it, and extracts specified bits of info from the contents.
    An Open Document Text (ODT) file was created beforehand, using OpenOffice. This file has the form of the desired printed spec sheet, but with specific words (tags) in the fields that will be replaced with data from the HDT dump file.
    print-specs unzips the ODT form.
    print-specs replaces the tags in the content.xml file with the values that it took from the HDT dump file.
    The ODT file is then rezipped again.
    The ODT file is converted to PDF.
    The PDF file is sent to the printer.

Setup for Printing Hardware Specs

    To allow hdt to dump to the tftp server, add -c to server_args in /etc/xinetd.d/tftp:

  service tftp
  {
    socket_type         = dgram
    protocol            = udp
    wait                = yes
    user                = root
    server              = /usr/sbin/in.tftpd
    server_args         = -s /tftpboot -v -v -c
    disable             = no
    per_source          = 11
    cps                 = 100 2
    flags               = IPv4
  }

    Create directory in /tftpboot for dumps, with permissions 777:

sudo mkdir /tftpboot/hwdumps; sudo chmod 777 /tftpboot/hwdumps

    Add stanza in /tftpboot/pxelinux.cfg/default. Note use of 'auto' command to tell client machine to reboot after hdt is run:

  
  label hdt_dump
      MENU LABEL Print hardware specs
      COM32 hdt/hdt.c32
      APPEND modules_alias=hdt/modules.ali modules_pcimap=hdt/modules.pci pciids=hdt/pci.ids dump_path=/hwdumps auto='dump; reboot;'

    Install openoffice.org-pyuno
    Install openoffice.org-headless
    Install unoconv. Get it from http://pkgs.repoforge.org/unoconv . Requires OpenOffice.org.

The print-specs and count-ram-slots.py scripts

The remaining steps below are carried out by the print-specs script, which uses the count-ram-slots.py script. Both live in /usr/local/bin/ on the PXE server. The print-specs script is called once per minute by cron (we use the login ID 'freegeek').

    File name of dump output is combination of client's MAC address and some other stuff.
    Output file from hdt is gzipped cpio archive. To break it out into plain text files:

gunzip <00-01-4a-9e-c4-aa+VGN-S560P+Sony_Corporation | cpio -id

    Get interesting values from cpu, dmi, memory, disks, etc. files. From erwan, the author of HDT:

cpu.flags.vmx or cpu.flags.smx → HW virt

vmx is HW virt from Intel
smx is HW virt from AMD
cpu.flags.lm  -> 64bit (lm means long mode); is true or false

    Unzip template ODT document. This will create some files and directories in the PWD.

unzip template.odt

    Modify content.xml. Use sed to replace tags with values extracted from hdt; direct output to temporary file, then move that temp file to content.xml. (Note that file is one line, contains no LF.)
    Rezip parts back into ODT file. Start by creating a new zip file that just contains the mimetype file. The -0 parameter means that the file will not be compressed. The -X parameter means that no extra file attributes will be stored.

zip -0 -X ../my-document.odt mimetype

    Next you can add the rest of the files:

zip -r ../my-document.odt * -x mimetype

    Convert an ODT document to PDF

unoconv -f pdf my-document.odt

    To print the PDF:

lpr -P lexmark my-document.pdf
What to do when 'Print Hardware Specs' doesn't print

The script that processes the hardware dumps and prints the sheets is run only once per minute, so there may be a lag from when you select “Print Hardware Specs” and when that data is actually processed. Further, if the is the first print job of the day, give it five-to-ten minutes, as it seems to be slow at the beginning. If nothing comes out even after several minutes, follow these steps:

    PXE boot a working machine. From the menu, choose 'DSL Linux'. This will boot a small linux, complete with GUI. The web browser should automatically come up, displaying some info about DSL Linux.
    In the address bar, enter 'http://192.168.49.1:631'. This will bring up the CUPS management screen (CUPS is Common Unix Printing System).
    From here, check the status of the hp printer, look for any print jobs that are stopped, etc. Make sure the printer is enabled, online, that there aren't any jobs stuck in its queue, etc.
    CUPS is where the problems usually can be found. But if CUPS looks okay, check the switch to which the printer is connected as it sometimes needs to be restarted.

Print-specs-post-build

We use HDT and the print-specs script to print sheets showing the specifications of newly donated computers. This has proven so successful that we've created a follow-up PXE menu choice & script called print-specs-post-build used to print a sheet listing all the components of a completed refurb machine. It's based on print-specs, but gives more details; for example, it includes the size of the hard drive, while print-specs does not because the drive is removed at donation time and put into the DBAN or spike path.
