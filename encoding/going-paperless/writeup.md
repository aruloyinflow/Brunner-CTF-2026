# Going Paperless

**Category:** Encoding · **Author:** Nissen

**Provided:** A sequence of numbers and an ASCII table

**Goal:** Find out what was printed

## Challenge Overview
Brunnerne Inc. is going paperless, so documents are typed on a computer and then printed for the
physical archive. The printer settings seem to be wrong, because everything is converted to
numbers before printing. This is what came out:
  98 114 117 110 110 101 114 123 97 115 99 105 105 95 103 114 101 101
  110 119 97 115 104 105 110 103 125

Flag format: brunner{...}.


![The challenge page, with the numbers boxed in red.](figure-1.png)

*The challenge page, with the numbers boxed in red.*

## Analysing the Challenge
Key observations:

• Encoding: the description explains that computers store characters as numbers and says the
  output looks like ASCII.

• Range: all the numbers fall between 95 and 125, where ASCII has the underscore, lowercase
  letters and braces.

• Flag shape: the sequence starts with 98 (b) and includes 123 ({) and ends with 125 (}).

Tools used: the provided ASCII table, dCode (dcode.fr).
![The ASCII table given with the challenge.](figure-2.png)

*The ASCII table given with the challenge.*

## Methodology
I entered the whole number sequence into the ASCII Code converter on dCode. It read the
numbers as decimal ASCII values and showed the text straight away.
![The dCode ASCII converter, with the decoded text boxed in red.](figure-3.png)

*The dCode ASCII converter, with the decoded text boxed in red.*

## Getting the Flag
The decoded text was already in the flag format.

Flag:

brunner{ascii_greenwashing}

## Takeaways
• Numbers in the range of printable characters are a strong sign of ASCII.

• Encoding is not encryption, so no key is needed to reverse it.

• Knowing a few values, such as 97 for a and 123 for {, helps to spot flags quickly.

## Screenshots

![screenshot](figure-4.png)
