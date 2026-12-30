# Bears

**Category:** Forensics · **Points:** 20

**Provided:** misc_bears.zip, containing a mascot image

**Goal:** Extract the hidden message from the image

## Challenge Overview
According to the description, new “synergy guidelines” mean that all confidential beet logistics are
now embedded directly into visual brand assets. The task is to extract the action items from the
attached mascot photo.
Flag format: brunner{...}, where the dots are replaced by the hidden text.


![The challenge page, with the task and attached file boxed in red.](figure-1.png)

*The challenge page, with the task and attached file boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: a zip file, which holds an image of a bear.

• Clue: the message is “embedded” in the image, so check its metadata as well as what is visible.

• Path: zip file, then image, then metadata, then flag.


![The mascot image from the zip file.](figure-2.png)

*The mascot image from the zip file.*

Tools used: Linux terminal, ExifTool.

## Methodology
I opened the zip file and found an image of a bear, bear.png. In my Linux terminal I ran ExifTool on
it:
 exiftool bear.png

The Comment field in the output contained the flag.

![ExifTool output, with the command and Comment field boxed in red.](figure-3.png)

*ExifTool output, with the command and Comment field boxed in red.*

## Getting the Flag
The comment already had the required wrapper, so it could be submitted as it was.

Flag:```brunner{b34rs_347_b337s}```

## Takeaways
• Check metadata first in image forensics, since it is quick and often enough.

• A picture can look ordinary while carrying text in its file fields.

• Remove unwanted metadata before sharing your own images.
