This is a work in progress.

Uninstall Ravada

    $ sudo apt purge ravada

Uninstall mysql

    $ sudo apt purge mysql-server
    $ sudo apt --purge autoremove

    Confirm you want to remove the databases

Uninstall libvirt and KVM

    $ sudo apt purge libvirt-daemon-system qemu-kvm
    $ sudo apt --purge autoremove

Remove virtual machine data:

    $ sudo rm -rf /var/lib/libvirt/images/
