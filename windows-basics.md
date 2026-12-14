# Windows Basics

- **Platform:** TryHackMe
- **Room:** [Windows Basics](https://tryhackme.com/room/windowsbasics)
- **Difficulty:** Easy
- **Date completed:** 14 December 2026
- **Scenario:** First day as a new employee at TryHatMe, using a Windows Server 2019 workstation

## About the room

In the previous room I learned what an operating system does in general. This room put that into practice on Windows, which is the system most people meet at school, work or home.

The scenario was my first day at a company called TryHatMe. I logged in to my workstation, explored the desktop, opened company folders, installed an application, checked the Task Manager and reviewed the security settings.

## Exploring the workspace

The room started with logging in and authentication. Windows has different account types: **Guest** accounts are heavily restricted, **Standard** accounts are for everyday use, and **Administrator** accounts have full control over the system. The lab machine logged me in as Administrator, so nothing was blocked while I explored.

From there I looked at the desktop and taskbar, including the Start menu, search, pinned applications and notifications. Then I opened **About your PC** in the Settings app to gather information about the machine:

- Device name: **TryHatMe**
- Installed RAM: **4.00 GB**
- Windows Server 2019 Datacenter version: **1809**

After that, I used File Explorer to open the `TryHatMe Onboarding` folder on the Desktop. Windows organises files in a hierarchy, where folders contain other folders and files, and every file has a full path showing exactly where it lives, like `C:\Users\Administrator\Desktop\TryHatMe Onboarding`. Inside the folder was a `Welcome.txt` file containing the first flag.

## Configuring and securing Windows

The second half of the room covered managing applications and security settings.

First, I installed the `TryHatMeWelcome` application from the onboarding folder, which gave me the second flag. The room also covered updating and uninstalling applications, and why keeping Windows and apps updated matters: updates often include security patches, not just new features.

Then I looked at the two places where Windows settings live. **Windows Settings** is the modern, central place for system, device and security settings, while the **Control Panel** is the older interface that still holds some administrative tools. In the Time & Language section, I found the machine's region was set to the **United States**.

Next, I opened **Task Manager**, which shows running applications and processes in real time across five tabs: Processes, Performance, Users, Details and Services. In the Users tab, I confirmed the logged-in account was **Administrator**.

Finally, I used **Windows Security** to run a custom scan of the onboarding folder. The scan detected a safe test file, `Virus:DOS/EICAR_Test_File`, and the affected item was named `tryhatmemaldoc.txt`. This showed how Windows' built-in protection finds and reports threats. The room also covered Windows Defender Firewall, which controls network traffic using rules across three profiles: Domain, Private and Public.

## Answers

| Question | Answer |
| --- | --- |
| What is the device name? | `TryHatMe` |
| How much RAM is installed? | `4.00 GB` |
| Which version of Windows Server 2019 Datacenter is installed? | `1809` |
| Flag in `Welcome.txt` | `THM{welcome_to_tryhatme!}` |
| Flag after installing and running the application | `THM{your_first_day!}` |
| Which country or region is the computer set to? | United States |
| Which account is currently logged in? | Administrator |
| File name in the scan's Affected items section | `tryhatmemaldoc.txt` |

## What I learned

I have used Windows for years, but mostly by clicking around without thinking about what is underneath. This room connected the everyday interface to the concepts from the previous room: account types are user management, Task Manager shows process and memory management happening live, and Windows Security and the firewall are the operating system's built-in protection layer.

Knowing where these tools live, and what they actually show, is the starting point for both using Windows properly and investigating it when something goes wrong.
