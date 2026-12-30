# Unknown Artist

**Category:** OSINT · **Points:** 100

> Upsolve — solved after the contest.

**Provided:** osint_unknown-artist.zip, containing Brunnerne Inc.mp3

**Goal:** Find the flag hidden on a secret platform

## Challenge Overview
An unknown artist at Brunnerne has been creating some music and using a secret platform to hide
a flag. The task is to find that platform and recover the flag. This was an upsolve, completed after
the CTF had ended.
Flag format: brunner{...}, where the dots are replaced by the hidden text.


![The challenge page, with the task and file boxed in red.](figure-1.png)

*The challenge page, with the task and file boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: an MP3 file, so its metadata is worth checking.

• Clue: the artist uses a platform to hide the flag, which the file may point to.

• Path: MP3 metadata, then the song page, then the artist’s tracks, then decoding.

Tools used: ExifTool, Suno, dCode (Base64 decoder).

## Methodology
I ran ExifTool on the file:

 exiftool Brunnerne\ Inc.mp3

The Source URL field pointed to a song on Suno. The lyrics in the metadata also hinted at a profile
and hidden tracks.

![ExifTool output, with the command and Source URL boxed in red.](figure-2.png)

*ExifTool output, with the command and Source URL boxed in red.*

The song page showed the artist as MH. Its description was a Base64 string,
**YnJ1bm5lcntmcg==**.

![The Suno song page, with the encoded description and “By MH” tab boxed.](figure-3.png)

*The Suno song page, with the encoded description and “By MH” tab boxed.*

MH’s tracks named Brunnerne Inc each carried a Base64 string as the description. I decoded them
on dCode, in order of their upload times.

![Track uploaded at 12:53 AM, which decodes to brunner{fr.](figure-4.png)

*Track uploaded at 12:53 AM, which decodes to **brunner{fr.***

![Track uploaded at 1:03 AM, which decodes to 0m_m374d47.](figure-5.png)

*Track uploaded at 1:03 AM, which decodes to **0m_m374d47.***

![Track uploaded at 1:05 AM, which decodes to 4_70_53cr3.](figure-6.png)

*Track uploaded at 1:05 AM, which decodes to **4_70_53cr3.***

![Track uploaded at 1:10 AM, which decodes to 7_50n9}.](figure-7.png)

*Track uploaded at 1:10 AM, which decodes to **7_50n9}.***

## Getting the Flag
Joining the four decoded parts in upload order gave the flag.

Flag:```brunner{fr0m_m374d474_70_53cr37_50n9}```

## Takeaways
• Check audio metadata as well as image metadata; it can hold links and lyrics.

• A string ending in == is a strong sign of Base64.

• If a decoded value looks cut off, look for more parts from the same author.
