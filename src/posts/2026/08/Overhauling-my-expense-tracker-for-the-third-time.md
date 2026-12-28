---
title: "Overhauling my expense tracker for the third time"
date: "2026-08-13"
tags:
- claude
- Expense Tracker

---

Reflecting on yourself is important. <!-- excerpt --> Looking back at the second/third edition of my [expense tracker](https://blog.rongying.co/posts/2019/8/revisiting-expense-tracker/), I didn't know how I wrote all that code by myself last time haha. 

## tldr

{% asset_img 'ui-v3-2026.png' 'expensetrackerv3' %}

Here's the new UI, developed by Claude, orchestrated by me. See the repo [here](https://github.com/kohrongying/expenses-tracker/).

## What changed in the app
I had gotten a Claude pro plan and just set the agent to work.

1. Re-iterate twice on the UI. 
    - The first UI was very typical AI generated. I prompted it again, specifically saying that I do not want a cookie-cutter AI version 
2. Decide what stays and what goes
    - Looked at old code and decided to replace redux with zustand (my app just wasn't big enough for all that frontloading of redux). Disclaimer I still dont know what [zustand](https://zustand-demo.pmnd.rs/) actually does
    - Migrated from Firebase realtime database to firestore (NoSQL is my good friend now)
    - Migrated from JS to TS (now just a matter of few minutes, given LLM)
    - Functionality wise, removed the income/investment/recurring portions and simplified to just expenses. AI is so good at analysis so analytics page was enhanced with more charts and more statistics
3. Refactor refactor
    - Of course, write tests first then AI to do major refactors
4. Major upgrades
    - Firebase SDK upgrade
    - React upgrade
    - Replace UI component with tailwindcss
    - Installed must-haves like eslint, prettier, react testing library

5. Improved efficiency
    - Optismistic Update - Saving an expense usually takes a few ms for the DB roundtrip which can feel slow. Update to change the UI first by displaying a success toast first. Any errors will be handled later.
    - Made it an actual PWA



## Thoughts

So much have changed in the last 12 months, advancements in ML/AI, LLMs that made coding with agents a reality now. 

Decision making still lies in the hands of Software Developers (yay ricebowl still secured?). Very much so, we take on the role of orchestrating and validating work done by AI. I know that means I no longer have to write unit tests or debug why my react test is failing (which I am thankful for, actually), but thinking about now also brings about a certain nostalgia and closure. That life as a software engineer is going to be so different from this point out. Nostalgia that new grad developers won't take the same paths we did, (struggle so much, scouring pages and pages of StackOverflow, just to find a one line config that works on some obscure page). 

I'm thankful to have experienced that era, and thankful to have had couple of years of experience under my belt before the AI storm hit. I would say its still very unpredictable, so given all that, all I can do is try to buckle in and not be thrown out or left behind. 