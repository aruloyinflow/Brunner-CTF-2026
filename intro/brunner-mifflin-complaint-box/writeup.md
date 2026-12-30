# Brunner Mifflin - Complaint Box

**Category:** Intro

**Provided:** An instanced website, Toby’s Complaint Box

**Goal:** Visit the complaint box and find the flag

## Challenge Overview
Toby, the HR representative at the Odense branch, takes employee feedback very seriously.
Whenever someone submits a complaint through the internal portal, he makes sure it is
documented and filed away. The task is to start an instance and visit Toby’s Complaint Box.

Flag format: brunner{...}, where the dots are replaced by the hidden text.

## Analysing the Challenge
Key observations:

• Starting point: a website with a complaint form (Employee Name, Subject of Complaint and
Complaint Details).

• Clue: submitting the form sends a request, and the server may return more than the page
shows.

• Path: open the Network tab, submit the form, then read the response.

Tools used: web browser, Developer Tools (Network tab).

## Methodology
I opened the challenge website, “Brunner Mifflin - Odense Branch”, then opened Developer Tools
with F12 and went to the Network tab.
I filled all three fields of the form with “rrr” and clicked Submit Complaint. The page only showed a
confirmation message: Toby successfully archived the complaint from rrr about rrr under his desk.

I then checked the Response tab of the Complaint request. It held the full JSON reply, which
included the flag:
 {"message": "Toby successfully archived the complaint from rrr about rrr under his
 desk",
 **"flag": "brunner{C0mpla1nt_f1led}"}**
 
![The confirmation message, the Complaint request and the flag in its response, boxed in red.](figure-1.png)

*The confirmation message, the Complaint request and the flag in its response, boxed in red.*
![Close-up of the Complaint request and its response.](figure-2.png)

*Close-up of the Complaint request and its response.*

## Getting the Flag
The response gave the flag with its wrapper, so it could be submitted as it was.

Flag:```brunner{C0mpla1nt_f1led}```

## Takeaways
• Look at the server’s response, not just what the page displays.

• Open the Network tab before submitting, so the request is recorded.

• Servers should only send the browser data the user is meant to see.
