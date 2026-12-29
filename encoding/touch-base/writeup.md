# Touch Base

**Category:** Encoding · **Author:** Quack

**Provided:** The Base64 string   YnJ1bm5lcnt0MHVjaDFuZ19iNHMzNjRfMTVfaDMxMTRfYjQ1M2Q

**Goal:** Decode the provided message to recover the flag

## Challenge Overview

Management has published a new mandate proclaiming that all communication must now use the
updated encoding protocol for touching base. The most recent message received was the following
string:

YnJ1bm5lcnt0MHVjaDFuZ19iNHMzNjRfMTVfaDMxMTRfYjQ1M2QhfQ==

I heard rumours from my colleagues about some sort of CyberChef being the new Head of
Communications behind the new mandate. Flag format: brunner{...} .

Touch Base – CTF Writeup                                                                    Page 1 of 3

Figure 1 – The challenge page showing the description and the encoded string.

## Analysing the Challenge

Name and description: Both the title Touch Base and the description mentioning an “encoding
protocol for touching base” point directly toward a Base encoding scheme.

Padding characters: The string ends with == , which is a classic indicator of Base64 padding.

Character set: The string consists only of uppercase letters, lowercase letters, digits, and trailing
equals signs, matching the standard RFC 4648 Base64 alphabet.

Tools used: dCode ( dcode.fr ) – Base64 Decoder (CyberChef can also be used).

## Methodology

Even though this challenge could have been solved using CyberChef, I prefer using dCode ( dcode.f
r ). After identifying the encoding as Base64, I pasted the entire string into the Base64 Decoder using
the standard RFC 4648 mode. The decoder immediately returned the plaintext flag.

Touch Base – CTF Writeup                                                                            Page 2 of 3

Figure 2 – The dCode Base64 decoder returning the decoded flag.

## Getting the Flag

The decoded output matched the required flag format directly.

Flag:

brunner{t0uch1ng_b4s364_15_h3114_b453d!}

## Takeaways

Strings ending in = or == with mixed alphanumeric characters are almost always Base64
encoded.

Encoding is not encryption—no secret key is required to reverse Base64 back to readable text.

Challenge titles and phrasing (like Touch Base) frequently hint at the exact encoding or cipher
needed.

Touch Base – CTF Writeup                                                                      Page 3 of 3

## Screenshots

![screenshot](figure-1.png)

![screenshot](figure-2.png)
