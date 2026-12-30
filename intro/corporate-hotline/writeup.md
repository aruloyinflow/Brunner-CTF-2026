# Corporate Hotline

**Category:** Intro · **Points:** 15

**Provided:** An instanced server and its ncat connection string

**Goal:** Connect to the hotline and find the flag

## Challenge Overview
Many BrunnerCTF challenges are instanced: a button starts a copy that is only available to your
team, and it gives either a website link or a connection string. In this task, Corporate has a hotline
we can connect to with ncat to see what it has to say.
Flag format: brunner{...}, where the dots are replaced by the hidden text.


![The challenge page, with the task and connection command boxed in red.](figure-1.png)

*The challenge page, with the task and connection command boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Starting point: the Start Challenge button, which gives the connection command.

• Clue: it is a hotline, so expect a menu of options to try.

• Path: start the instance, connect with ncat, then try the menu options.

Tools used: Linux terminal, ncat.

## Methodology
I started the challenge and connected to it from my Linux terminal:
 ```ncat --ssl corporate-hotline-fbfb67abbb886607-global.challs.brunnerne.xyz 1337```

The hotline offered three options. Option 1 (Sales) and option 2 (IT Helpdesk) returned only short
messages. I reconnected and chose option 3, important corporate information, which printed the
flag.


![The three attempts, with the last connection and option 3 boxed in red.](figure-2.png)

*The three attempts, with the last connection and option 3 boxed in red.*

## Getting the Flag
The hotline printed the flag with its wrapper, so it could be submitted as it was.

Flag:```brunner{your_call_is_very_important_to_us}```

## Takeaways
• Try every menu option before assuming there is nothing to find.

• The --ssl flag makes ncat use an encrypted connection, so copy the whole command.

• Instances expire, so note results as you go.
