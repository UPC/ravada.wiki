See [done roadmap](https://github.com/UPC/ravada/wiki/Roadmap_done) entries

# Next features

## Release 2.3

* Users and Groups ( without LDAP ) [feat/sql_groups]
* Host Devices in nodes [#2035]
* Clock Offset Management [#2033]

## Release 2.4

* Independent Nodes support
* Virtual Machines Bundles

## Release 2.5

* VFIO auto configuration

## Release 3.0

* Refactored frontend with VUE

# Other tasks

These tasks are not planned for a very next release. We are open to suggestions and votes.

* HTML Console ( SPICE, VNC or other )
* RDP config file downloadable like .vv for SPICE
* Continuous Integration
* Snapshot management
* Debian package
* Improve the frontend look and feel
* Polish the JS API and document
* Packer configuration files for creating VMs ( https://gist.github.com/chrisoldwood/aeec1e6876dadcc407109896d8d8aac7 )
* Polish start/stop clone screen: make it more intuitive and usable
* Manage remote PCs
* Enable VLAN in the KVM domains. We could use Open Virtual Switch (OVS). Here is an interesting article about it: http://blog.scottlowe.org/2012/11/07/using-vlans-with-ovs-and-libvirt/
* Bootstrap theme
* Running Mac OS X on QEMU/KVM https://github.com/kholia/OSX-KVM
* Enable Base VM support on Child Node Only [issue #1741](https://github.com/UPC/ravada/issues/1741)
* Docker installation: Disable localhost for virtual provisioning
* Improve Bookings
    - extend and reduce reservation date suggested by @jresteban
    - add permissions to grant users access to the bookings


# Contact

Feeling like helping ? Contact us at ravada@telecos.upc.edu , vote in https://github.com/UPC/Ravada/issues/