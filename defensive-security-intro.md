# Defensive Security Intro

- **Platform:** TryHackMe
- **Room:** [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintroexp)
- **Difficulty:** Easy
- **Date completed:** 13 December 2026
- **Scenario:** Defending the FakeBank website from an ongoing attack

## About the room

After the Offensive Security Intro room, this one showed me the other side. Instead of attacking FakeBank, I was the defender. My job was to spot the hacker in a security dashboard, work out what they were doing, and stop them.

A defender's job is to notice when something is wrong, protect the company, and stop the hacker before they cause damage. This room simulated that work using a security dashboard with alerts, similar to what a real security team would watch.

## What I did

1. I opened the security dashboard and reviewed the recent alerts. Most of them were normal noise, so I had to find the one that looked genuinely suspicious.
2. The suspicious alert showed an attack coming from the IP address **32.122.195.63**.
3. I clicked **Investigate** to look closer at what the hacker was doing. The dashboard showed a list of pages they had tried to visit, and the most recent one was `https://fakebank.com/admin`.
4. This told me the hacker was searching for hidden pages on the website, the same kind of directory searching I had done myself with `dirb` in the previous room.
5. To stop the attack, I used the dashboard controls to:
   - block the hacker's IP address, **32.122.195.63**,
   - slow down how quickly the important pages could be accessed, and
   - turn on extra protection so the same attack would be harder to repeat.
6. Once all three protections were on, the dashboard confirmed the hacker had been stopped and showed the flag.

## Answers

| Question | Answer |
| --- | --- |
| What does a defender do when a hack is detected? | Notice the attack, protect the company, and stop the hacker |
| What IP address is the attack coming from? | `32.122.195.63` |
| What is the latest URL the hacker found? | `https://fakebank.com/admin` |
| Flag shown when the hacker was stopped | `THM{FAKEBANK-SECURED}` |

## What I learned

The biggest lesson was that defending is not just about blocking someone straight away. First I had to find the real alert among the noise, then investigate what the attacker was actually doing, and only then stop them. Blocking the IP address cut off the attack, slowing down access made repeated attempts harder, and turning on protection helped stop the same thing happening again.

It also helped doing this right after the offensive room. I had just used directory searching to find a hidden page on FakeBank, and in this room I saw what that same activity looks like from the defender's side, as alerts on a dashboard.

## Tools used

- Simulated security dashboard — for reviewing alerts and investigating the attack
- Dashboard protection controls — for blocking the attacker's IP address and slowing down access to important pages
