# Data Representation

- **Platform:** TryHackMe
- **Room:** [Data Representation](https://tryhackme.com/room/datarepresentation)
- **Date completed:** 22 December 2026
- **Topic:** How computers represent colours and numbers using bits

## About the room

This room explained something I had never properly thought about: computers only understand two states, which we write as 0 and 1, yet they represent millions of colours and do all their calculations with just that.

Humans use the decimal system, with digits from 0 to 9, for everyday counting and prices. Computers are limited to binary, with only 0 and 1. The room showed how colours and numbers are built up from those two digits, and why binary and hexadecimal matter in security work. When you inspect a packet capture, a memory dump or a malware sample, the raw bytes appear in hexadecimal, and a file's type is often identified by its first few bytes. A PNG image, for example, starts with `89 50 4E 47`.

## Representing colours

The room started with a simple idea. A colour on a screen is made by mixing red, green and blue light. If each light can only be on or off, there are 2 × 2 × 2 = 8 possible colours, and each one can be written with three bits. For example, `100` is red only, `011` is green and blue together, which gives cyan, and `111` is all three lights on, which gives white. A single digit that is either 0 or 1 is called a **bit**.

Eight colours is not enough for real screens, so each light instead has 256 levels of brightness. That gives 256 × 256 × 256 = 16,777,216 colours, which is more than 16 million. Representing 256 levels needs 8 bits, and a group of 8 bits is a **byte**. So a colour is stored as 3 bytes, or 24 bits: one byte each for red, green and blue.

Writing 24 bits for every colour is painful to read, which is where hexadecimal helps. Every group of 4 bits becomes one hexadecimal digit, so each byte is just two hex digits. A colour like `#A3EA2A` is the same information as 24 bits, written in a way humans can actually read.

Using the room's converter site, I worked through the colour questions. `#3BC81E` appears green, because its green byte is much brighter than the red and blue bytes. The binary representation of `#EB0037` is `11101011 00000000 00110111`, and the decimal representation of `#D4D8DF` is 212, 216, 223 for its red, green and blue bytes.

## Binary and hexadecimal numbers

The second half of the room covered the maths behind the number systems. The key idea is that a digit's position decides its value. In decimal, each position is worth 10 times the one to its right. In binary, each position is worth 2 times, and in hexadecimal, 16 times.

For binary, there is a fast way to convert by hand. Write the place values above the bits, starting from the right: 1, 2, 4, 8, doubling each time. Then add the place values that sit above a 1. For `1010`, the 8 and the 2 sit above 1s, so the value is 10.

Hexadecimal is base 16, so its digits run from `0` to `F`, where `A` to `F` stand for 10 to 15. Converting hex to decimal works the same way as binary, except each position is a power of 16. For example, `3C` is 3 × 16 + 12 = 60 in decimal.

The room also briefly covered octal, which is base 8 and groups 3 bits into one digit. It is less commonly seen on modern systems, but it follows the same pattern.

## Answers

| Question | Answer |
| --- | --- |
| Preview `#3BC81E`. In one word, what colour does it appear to be? | Green |
| Binary representation of `#EB0037` | `11101011 00000000 00110111` |
| Decimal representation of `#D4D8DF` | 212, 216, 223 |
| Hexadecimal `FF` in binary | `11111111` |
| Hexadecimal `AB` in decimal | 171 |
| `FFFFFF` as one number, rounded to the nearest million | 17 million |

## What I learned

The main thing I took from this room is that binary, hexadecimal and decimal are not three different kinds of data. They are three ways of writing the same values, and each one is useful in a different situation. Binary is what the hardware actually stores, hexadecimal is the compact way humans read raw bytes, and decimal is what we use for everyday numbers.

That connection is what makes hex dumps in security tools readable instead of looking like noise. The next room, Data Encoding, builds on this by covering how letters and emojis are stored as bits.
