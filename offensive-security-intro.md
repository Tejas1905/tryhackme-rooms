# Offensive Security Intro

- **Platform:** TryHackMe
- **Room:** [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintrokKx12)
- **Difficulty:** Easy
- **Date completed:** 13 December 2026
- **Target:** FakeBank, a simulated banking website in the TryHackMe lab

## About the room

This was my first TryHackMe room. It introduced offensive security, which means thinking like an attacker and looking for weaknesses in a system before a real attacker finds them. The practical part used FakeBank, a fake banking website made for practising in a safe and legal lab environment.

The goal was to find a weakness in the website. In this case, the problem was a hidden page that could still be opened by anyone who knew, or found, its address.

## What I did

1. I opened the FakeBank website in the lab and noted my account number, **8881**.
2. I opened the terminal on the lab machine.
3. I used `dirb` to search for pages on the website that were not shown in the normal navigation:

   ```bash
   dirb http://fakebank.thm
   ```

4. The scan found two pages:
   - `http://fakebank.thm/images`
   - `http://fakebank.thm/bank-transfer`
5. The `/bank-transfer` page was the important one. It opened a transfer page that should not have been available to a normal user.
6. I used that page to deposit **$2000** into account **8881**.
7. I went back to my account page and checked that the balance had become positive. The room then showed the completion message.

## Answers

| Question | Answer |
| --- | --- |
| Which term describes simulating a hacker's actions to find weaknesses? | Offensive Security |
| What is the bank account number in the FakeBank application? | `8881` |
| What is the other hidden URL found by `dirb`? | `http://fakebank.thm/bank-transfer` |
| What were the green words shown after the balance became positive? | `BANK-HACKED` |

## What I learned

The main lesson from this room was that hiding a page is not the same as protecting it. The `/bank-transfer` page was not linked anywhere obvious, but it was still accessible once I found the address. A sensitive page like that needs proper login checks and permission checks on the server, so only authorised users can open it and use it.

I also learned how directory enumeration works at a basic level. Tools like `dirb` try common page names against a website and report the ones that exist, which can reveal pages the site owner did not intend visitors to find.

## Tools used

- `dirb` — for finding hidden pages on the FakeBank website
- Web browser — for opening FakeBank and the discovered transfer page
