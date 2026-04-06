# About Setup Scripts

Vibranium intentionally avoids installing or configuring components that may not be useful to everyone.
For this reason, it provides a **Setup** option (currently for Docker, Secure Boot, QEMU, and Firewall).
At any convenient time, you can go to ***Vibranium Menu > Setup*** and install or configure a component in about a minute.

## Docker

Vibranium installs Docker and its supporting components, configures user groups, sets up the firewall (if active), enables necessary services, and more.
All you need to do is run the setup and wait for about half a minute.

## QEMU

Vibranium can install and configure QEMU virtualization in moments.
Everything is included: networking, firewall rules, services, and sockets.
Run the setup, wait about a minute while the script does everything, then simply launch `virt-manager`.

## Firewall

Automatically configures `ufw`, finely tuned for local networks, SSH, Docker (if installed), QEMU VMs (if installed), LocalSend, Syncthing, and more.
Zero effort, fully working setup.

## Secure Boot

Yes, you read that right — you can set up Secure Boot without manual hassle (aside from enabling Setup Mode in the BIOS).
The script downloads `sbctl`, detects the mounted ESP partition, creates Secure Boot keys, signs EFI files, and prompts for a reboot. That’s it — setup complete.
