# Some examples uses case of ovcmd:

## Auto installation
the verb autoinstall can be used to boot a VM on a custom kernel that will launch an installation, once finished, the original boot setup is put back. I use it to launch centos installation using pxe and kickstart.

I use it with:

    ovcmd vm -n testvm01 autoinstall -T pxekernel.yaml -V osversion 7 -V hostname testvm01.

The template used is:

    -- 
      kernel: /data/ovirt/isolinux${osversion}/vmlinuz
      initrd: /data/ovirt/isolinux${osversion}/initrd.img
      cmdline: ks=http://installserver/KickStart/ks${osversion}.cfg os_version=${osversion} initrd=initrd.img ip=eth0:dhcp inst.sshd net.ifnames=0 product=oVirtNode install_type=automated console=tty0 poweroff hostname=${hostname} noipv6 sshd=1 ${options:}

## Single node cluster

I have a bunch of old ProLiant DL185 G5. I configured them to be single-node cluster. I create two disks on them, one will be system, the second on will be directly used by oVirt, without a file system on it. Three VLAN are added to the server.
It used with:

    ovcmd eval -v host_name $hostname samples/single_node_cluster.py

The code for this script is found at <https://github.com/fbacchella/ovirtcmd/blob/master/samples/single_node_cluster.py>