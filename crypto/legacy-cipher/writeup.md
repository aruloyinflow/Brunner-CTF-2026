# Legacy Cipher

**Category:** Crypto · **Author:** MiKi

**Provided:** The ciphertext euxqqhu{fdhvdu_flskhu_lv_hdvb}

**Goal:** Decrypt the ciphertext

## Challenge Overview
We get this description and a line of ciphertext:
  Ugh, I'm so tired of our senior dev Caesar. He insists on using his own
  legacy encryption system for all secrets even though I've told him a
  million times it's been deprecated for centuries.

  euxqqhu{fdhvdu_flskhu_lv_hdvb}

Flag format: brunner{...}.


![The challenge page, with the ciphertext boxed in red.](figure-1.png)

*The challenge page, with the ciphertext boxed in red.*

## Analysing the Challenge
Key observations:

• Name: the senior dev is called Caesar, and the system is centuries old, which points to the
  Caesar cipher.

• Ciphertext: the braces and underscores are unchanged, so only the letters are shifted.

• Known start: the flag begins with “brunner”, so the first letter, e, must decrypt to b.

Tools used: dCode (dcode.fr).

## Methodology
Going from e to b means moving 3 letters back, which is the same as moving 23 letters forward. I
entered the ciphertext into the Caesar Cipher decoder on dCode with 23 as the shift/key, which
gave a readable flag.
![The Caesar Cipher decoder, with the decrypted text boxed in red.](figure-2.png)

*The Caesar Cipher decoder, with the decrypted text boxed in red.*

dCode’s ROT Cipher decoder gives the same text, listed as +3 on the A–Z alphabet.
![The ROT Cipher decoder, with the matching result boxed in red.](figure-3.png)

*The ROT Cipher decoder, with the matching result boxed in red.*

## Getting the Flag
The decrypted text was already in the flag format.

Flag:```brunner{caesar_cipher_is_easy}```

## Takeaways
• Challenge names and descriptions often name the cipher.

• A known flag prefix is enough to work out a Caesar shift.

• The Caesar cipher has very few keys, so it offers no real security.
