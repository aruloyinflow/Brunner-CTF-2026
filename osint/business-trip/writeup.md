# Business Trip

**Category:** OSINT · **Points:** 25

**Provided:** osint_business-trip.zip, containing a mountain photo

**Goal:** Name the mountain in the picture

## Challenge Overview
The story says a company sent its employee on a business trip to close an important deal with a
major supplier, but the employee went skiing on company time instead. The task is to name the
mountain in the picture they brought back.
Flag format: brunner{}, wrapped around the mountain’s name without “Mount” or “Mt.”. For
example, Mount Fuji would be written as brunner{fuji}.


![The challenge page, with the task, flag format and file boxed in red.](figure-1.png)

*The challenge page, with the task, flag format and file boxed in red.*

## Analysing the Challenge
Key observations:

• Starting point: a single photo from the zip file.

• Clue: the mention of skiing, together with snow and jagged rocky peaks, points to a mountain ski
area.

• Path: photo, then reverse image search, then mountain name.


![The provided photo, with the prominent peak boxed in red.](figure-2.png)

*The provided photo, with the prominent peak boxed in red.*

Tools used: reverse image search.

## Methodology
Opening the file gave an image of a mountain trail. A reverse image search showed that it was
taken from the summit area of Mount Lagazuoi in the Dolomites of northern Italy, near Cortina
d’Ampezzo.
The same result names the large peak on the left as Tofana di Rozes. The accepted answer was
the viewpoint, Lagazuoi.


![The search result, with both mountain names boxed in red.](figure-3.png)

*The search result, with both mountain names boxed in red.*

## Getting the Flag
Dropping “Mount” and wrapping the name in lowercase gave the flag.

Flag:```brunner{lagazuoi}```

## Takeaways
• Reverse image search works well on landscapes with a distinctive skyline.

• A result may name both the viewpoint and the peaks seen from it, so be ready to try both.

• Follow the flag format closely, including what to leave out.
