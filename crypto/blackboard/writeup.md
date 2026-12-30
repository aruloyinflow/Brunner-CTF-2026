# Blackboard

**Category:** Crypto · **Author:** Togby

**Provided:** misc_blackboard.zip, containing an image of a blackboard

**Goal:** Decipher the drawings on the blackboard

## Challenge Overview
We get a zip file and this description:
  Arthur called me into his office, yet when I stepped inside, he was
  nowhere to be found - only some leftover cake at his desk. I decided
  to wait. As I looked around, I wondered, "What's this on his
  blackboard?" A series of drawings caught my eyes and I couldn't help
  but wonder: Why would he draw this?

Flag format: the deciphered words in lowercase, joined with underscores and wrapped in
brunner{}. For example, "arthur is gone" becomes brunner{arthur_is_gone}.


![The challenge page, with the description boxed in red.](figure-1.png)

*The challenge page, with the description boxed in red.*

## Analysing the Challenge
After downloading and opening the zip file, I found this image:

![The blackboard from the zip file.](figure-2.png)

*The blackboard from the zip file.*

Key observations:

• Drawings: a row of stick figures posing in different ways, so each pose probably stands for a
  letter.

• Last symbol: the row ends with a plain letter K instead of a figure.

• Cipher: searching for it online showed that this is the Dancing Men cipher.

Tools used: Google, dCode (dcode.fr).

## Methodology
I opened the Dancing Men Cipher decoder on dcode.fr and entered the figures from the blackboard
in order, followed by the final K. Decrypting them gave:
  NOSHITSHERLOCK
  
![The dCode decoder, with the result boxed in red.](figure-3.png)

*The dCode decoder, with the result boxed in red.*

## Getting the Flag
I split the result into words, changed it to lowercase and joined the words with underscores,
following the flag format.

Flag:```brunner{no_shit_sherlock}```

## Takeaways
• Unusual drawings in a crypto challenge often point to a symbol substitution cipher.

• Searching for a description of the symbols is a quick way to identify the cipher.

• Check the flag format before submitting, including case and separators.
