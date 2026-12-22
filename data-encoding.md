# Data Encoding

- **Platform:** TryHackMe
- **Room:** [Data Encoding](https://tryhackme.com/room/dataencoding)
- **Date completed:** 22 December 2026
- **Topic:** How computers encode characters, from ASCII to Unicode

## About the room

This room followed on from [Data Representation](data-representation.md). That room covered how numbers and colours are stored as bits. This one answered the next question: if everything is stored as numbers, how do letters, punctuation and emojis work?

The answer is that characters are just numbers with agreed meanings, and that agreement is called an **encoding**. Each character is assigned a numeric code, so a string of text becomes a sequence of numbers that the computer stores and moves around like any other data. This also explains the weird gibberish you sometimes see in a document or subtitle file. The file was saved with one encoding and opened with another, so the same numbers get read as different characters.

Encoding matters in security too. A filter might check text in one encoding while the server decodes it in another, letting a payload slip past. Attackers also disguise web addresses using look-alike letters from other alphabets. Understanding how text becomes numbers helps spot those tricks.

## ASCII

ASCII, the American Standard Code for Information Interchange, is an early encoding from 1963. It uses numbers 0 to 127 to represent English letters, digits, punctuation and some control characters, which means it only needs seven bits.

A few things stood out from the ASCII table. Letters and digits are in order, so `a`, `b` and `c` are hex `61`, `62` and `63`, and uppercase `A` to `Z` run from `41` to `5A`. If you know one code, you can work out its neighbours. Not every code is printable either. Codes 0 to 31 and code 127 are control characters, which tell a device to do something instead of printing a symbol. Code 10, for example, is `LF`, the line feed at the end of a line.

The room showed what a file containing "TryHackMe" actually looks like at the byte level. In hexadecimal, the file is `54 72 79 48 61 63 6b 4d 65 0a`, where the last byte, `0a`, is the newline. The editor reads those bytes and displays the letters, but on disk it is only numbers.

ASCII was built for English, so it has no room for characters like `ñ`, `ü` or `ł`. Adding an eighth bit gave 128 more characters, and standards like ISO-8859-1 and ISO-8859-2 each covered a different set of European languages. The problem is that the same byte means different letters in different standards. A document saved as ISO-8859-1 and opened as ISO-8859-2 shows the wrong characters, which is exactly where the gibberish comes from.

## Unicode and UTF

Unicode fixed this by giving every character from every writing system its own unique code point. For example, `U+0041` is the Latin letter "A", `U+03A9` is the Greek "Ω", and `U+3042` is the Japanese hiragana "あ". The current standard defines close to 157 thousand characters, including almost 4,000 emoji sequences, so different languages and symbols can sit in the same file without picking a regional encoding first.

Unicode assigns the numbers, and the UTF formats decide how those numbers are stored as bytes:

- **UTF-8** uses 1 to 4 bytes depending on the character. ASCII characters use exactly 1 byte, identical to original ASCII, so it is backward compatible. Characters like Ω use 2 bytes, most Chinese and Japanese characters use 3, and emoji use 4. It is the common encoding on the modern web.
- **UTF-16** uses 2 or 4 bytes. Common characters fit in one 16-bit unit, while rarer ones like most emoji need a surrogate pair of two units. The fire emoji, `U+1F525`, is stored as the pair `D83D DD25`, and neither half means anything on its own.
- **UTF-32** is the simplest and most wasteful. Every character uses exactly 4 bytes, so "A" is `U+00000041` and the fire emoji is `U+0001F525`.

The room explained why the fire emoji needs 4 bytes. Its code point takes 17 bits, which is one bit too many for a single 16-bit unit, so UTF-16 needs a pair. UTF-8 needs 4 bytes as well, because some bits in each byte are spent marking how the bytes fit together.

## Answers

| Question | Answer |
| --- | --- |
| ASCII code in decimal for `@` | 64 |
| Character with ASCII code 35 in decimal | `#` |
| Abbreviated name of the control character with ASCII code 7 | `BEL` |
| UTF-32 encoding of 😌 | `U+0001F60C` |
| UTF-16 encoding of シ | `U+30B7` |
| Character with UTF-16 encoding `U+2615` | ☕ |
| Character with UTF-16 encoding `U+2658` | ♘ |

## What I learned

The main idea I took from this room is the difference between representation and encoding. Representation is data living as bits and numbers in memory. Encoding is the agreed mapping between those numbers and what they mean, like which number is the letter "A".

That is why the same file can look fine in one program and like gibberish in another. The bytes did not change, only the mapping used to read them. It also made the earlier rooms click together: bits store numbers, numbers store colours and characters, and the encoding decides what those numbers mean.
