# Network cloning with Clonezilla, PXE and multicast

Lab project from my ASIX course (Network Systems Administration) at La Salle Gràcia, Barcelona.

**Goal:** clone an Ubuntu server to several empty machines at once over the network, the way you would set up a room of computers or a group of servers.

## How it works

1. **Save the image:** I saved an image of the source Ubuntu machine to a second disk with Clonezilla. Only the used blocks are copied (`partclone`), so the **4 GB of data were compressed to 1.9 GB**.
2. **Lite Server:** the same machine then boots as a **Clonezilla Lite Server**, which provides DHCP, TFTP and the multicast transfer itself, with no extra server to set up.
3. **PXE boot:** the empty clients (10 GB disk, network boot first) **boot over the network with PXE** and connect to the server.
4. **Multicast:** the server sends the image **by multicast**, a single stream that every client receives at the same time. Result: **2 machines cloned at once in about 8 minutes**.

## Things I had to watch out for

- **BIOS vs UEFI:** the image was made from a BIOS machine (with a 1 MB BIOS boot partition), so the clients had to be BIOS too. A UEFI client would look for an EFI partition that doesn't exist.
- **After cloning:** clones are exact copies, so things that should be unique have to change: hostname, `/etc/machine-id` and the SSH host keys. Otherwise the machines conflict on the network.
- **Why Clonezilla:** free, runs as a live system with nothing to install, and supports PXE and multicast out of the box. I compared it with alternatives such as FOG, which keeps a list of machines but needs a dedicated server.

Report with screenshots: [`clonezilla-multicast-report.pdf`](clonezilla-multicast-report.pdf) (in Catalan)

## Skills

Clonezilla · PXE · Multicast · DHCP · TFTP · Linux · VirtualBox · System deployment
