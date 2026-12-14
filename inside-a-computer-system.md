# Inside a Computer System

- **Platform:** TryHackMe
- **Room:** [Inside a Computer System](https://tryhackme.com/room/insideacomputerQwe)
- **Date completed:** 14 December 2026
- **Module:** Computer Fundamentals

## About the room

This was the first room of the Computer Fundamentals module. The idea behind it is simple: before learning how to secure a computer, I should understand what is actually inside one and how the parts work together.

The room used a castle analogy that I liked. Trying to defend a computer you do not understand is like defending a castle you have never seen. You would not know where the important rooms are, who can enter them, or what needs protecting most.

## The main components

The room compared the parts of a computer to parts of the human body, which made them easy to remember:

| Component | What it does |
| --- | --- |
| CPU | The brain. It runs instructions and does the calculations. |
| RAM | Short-term memory. It holds what the computer is using right now, and it is cleared when the power goes off. |
| Storage (HDD / SSD) | Long-term memory. It keeps the operating system, files and programs even when the computer is off. |
| Motherboard | The main board that connects everything together so the parts can communicate. |
| PSU | The power supply. It takes power from the wall and gives each component the power it needs. |
| GPU | Handles the graphics and everything shown on the screen. |

After going through the components, I completed the interactive exercise on the static site, placing each part where it belongs, and received the first flag.

## What happens when you press the start button

The second half of the room explained the boot process, step by step:

1. **Power button** — pressing it signals the PSU to let power flow to the components.
2. **Firmware starts** — the UEFI firmware wakes the components up. BIOS does the same job on older systems, but UEFI has mostly replaced it.
3. **Power-On Self Test (POST)** — the UEFI checks that the required components are present, configured correctly and working. If something is wrong, this is where the alarm signals come from.
4. **Select boot device** — the UEFI looks through its ordered list to find where the operating system is stored.
5. **Bootloader** — the bootloader loads the operating system from the boot device into RAM, and then the UEFI hands control of the computer over to the operating system.

I then completed the boot process exercise on the static site and received the second flag.

## Flags

| Exercise | Flag |
| --- | --- |
| Identifying the computer components | `THM{4llpccomp0n3nts1d3nt1f13d}` |
| The boot process exercise | `THM{pc5ucce55fully5t4rt3d}` |

## What I learned

Some of the hardware side felt familiar to me, but the boot process was the part I had never really thought about. A computer does a lot of work before the operating system even appears, and each step depends on the one before it.

The room also pointed out why this matters for security. The boot process can be targeted by attackers, because it runs before the operating system and its protections are fully loaded. Understanding the normal order of steps is what makes it possible to spot when something in that order has been tampered with.
