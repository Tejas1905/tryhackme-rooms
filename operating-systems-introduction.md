# Operating Systems: Introduction

- **Platform:** TryHackMe
- **Room:** [Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction)
- **Date completed:** 14 December 2026
- **Scenario:** Investigating an old computer gifted by a friend

## About the room

After learning about the physical components of a computer, this room covered the invisible layer that ties them together: the operating system.

The scenario was that a friend had gifted me their old computer, and I had to investigate what I was actually dealing with. That gave the theory a practical side, because I had to use the operating system itself to gather information about the machine.

The room compared a computer to a busy airport. The hardware is the runways and planes, the applications are the airlines and passengers, and the operating system is air traffic control, directing everything so nothing crashes into each other.

## Kernel space and user space

The most important idea in this room was the separation between two privilege levels:

- **Kernel space** is the privileged core of the operating system. The kernel runs here and has unrestricted access to the CPU, memory, storage and hardware.
- **User space** is where normal applications run. Apps cannot touch the hardware directly. When they need to open a file, play a sound or connect to Wi-Fi, they ask the kernel to do it for them through a system call.

This separation is a security feature. If one app misbehaves or gets compromised, it is still trapped in user space and cannot directly control the whole machine.

## What the operating system actually does

The room broke the operating system's job into five main responsibilities:

1. **Process management** — creating, scheduling and stopping running programs, and deciding how much CPU time each one gets.
2. **Memory management** — giving RAM to programs, keeping each program's memory separate, and taking it back when programs close.
3. **File system management** — organising files into directories and handling names, paths and permissions.
4. **User management** — handling user accounts, logins and who is allowed to access what.
5. **Device management** — loading drivers so apps can use hardware like printers and mice without knowing the details.

The operating system is also the first layer of security on a machine. Before any antivirus or firewall, it already handles authentication, permissions, isolation between processes, and protection of critical system files.

## GUI, CLI and the OS landscape

I also looked at the two ways of interacting with an operating system. The **GUI** is the visual side with windows and icons, which is easy but limited. The **CLI** is text commands, which is faster and more precise once you know the commands.

The room then covered the main types of operating systems: desktop, server, mobile, embedded and virtual/cloud. Different devices need different designs, which is why there are so many operating systems instead of one that fits everything. Linux is a good example, since it is not one system but a family of distributions like Ubuntu, Debian and Fedora.

## Investigating the machine

For the practical part, I started the lab machine and used the `About This Computer` shortcut to open the System Monitor. From there I found:

- The machine was running **Ubuntu MATE 1.26.2**
- It had **1.9 GiB** of memory allocated
- The `/dev/root` device used the **ext4** file system type

Then I opened the Home directory and found **3 user directories**. I navigated into Alex's home directory, opened the `Documents` folder, and found a `note.txt` file containing the flag.

## Answers

| Question | Answer |
| --- | --- |
| Which OS space has unrestricted access to the hardware? | Kernel space |
| Which OS responsibility manages user accounts, authentication and permissions? | User management |
| What version of Ubuntu MATE is the machine running? | `1.26.2` |
| How much memory is allocated to the machine? | `1.9 GiB` |
| What type is listed for the `/dev/root` device? | `ext4` |
| How many user directories exist in Home? | `3` |
| Flag in Alex's `note.txt` | `THM{new_pc_for_free!}` |

## What I learned

Before this room, I mostly thought of the operating system as just the screen I click around on. Now I understand it is the manager sitting between me, my apps and the hardware, deciding who gets what resources and who is allowed to do what.

The kernel space and user space separation stood out the most, because it explains a lot about security. Many attacks are really about escaping from the restricted user space into the privileged kernel space. Knowing where that boundary is, and why it exists, makes later security topics much easier to understand.
