# Suspend inactive Virtual Machines

Requires:
* agent
* installed OS internals

## Example in Linux

Search from /run/users for a file called _screenShield.locked_ or _wayland-0.lock_
Check the file date, if it is older than X minutes, suspend the virtual machine

Thanks to Victor Mora
