(Copied verbatim from Telegram chat so we can work on it) Thanks to J.M

I would like to ask if it would be possible to implement in Ravada software the SPICE's features:

- folder sharing with spice's client machine.
- two way audio playback and capture.
- smartcard redirection.

From what I have been able to understand reading spice's documentation, I think there is a need to implement some settings related to libvirt in the vdi manager in order to enable these features for each launched VM.


It would be nice to have some kind of switch or check box in the VM configuration web pane to enable and disable these features.

## Folder sharing

It can be achieved right now plugging an USB pen in the client PC. Also I haven't tried recently but I recall you can drag and drop files if the qemu-guest agent is installed.

https://www.spice-space.org/spice-user-manual.html#_folder_sharing

## Spice CAC smartcard redirection:

https://www.spice-space.org/spice-user-manual.html#_cac_smartcard_redirection

## Spice audio:

https://www.spice-space.org/spice-user-manual.html#_running_qemu_manually

