# SKIF Ireland grading tracker

A simple, no-dependency website for SKIF Ireland karate gradings. Tap a grade (shown as a button coloured by the belt you wear going into that grading, e.g. 4th Kyu in purple) to see only that grade's requirements: kihon grouped by stance, kata, and kumite with the exact numbered sequences laid out underneath. Tick items as you practise them.

**Live site:** https://gwavin.github.io/skif-grading-tracker/ (add `#k5` to open a grade directly: `#k9` to `#k1`, `#d1` to `#d6`)

## How it's put together

- **The SKIF Ireland grading syllabus PDF is the authority for every requirement.** It's transcribed faithfully, including the shared 9th/8th Kyu and 2nd/1st Kyu rows and their per-grade differences. The full PDF-order syllabus is at the bottom of the page.
- Extra information from public sources is marked with a blue **+** and a source link. It never replaces PDF content. It covers belt colours, which side (left/right) some kumite is done on, plain meanings of Japanese terms, short "what examiners look for" notes, and SKIF Europe's suggested minimum times between dan gradings.
- Sources: Bushido Karate Club (Cork) grading page and syllabus copy, Mayfield Renshukan Karate Club's SKIF grading syllabus page, SKIF Europe dan grading rules, and general Shotokan references. Where sources differ (for example other organisations use other belt colours), the page says so.

## Things that are still unclear

- 3rd Kyu "Examiner choice from No.1-4": every source repeats the wording without saying which list of numbers it means.
- Belt colours vary by club. The two Irish club sites agree with each other, but check with your instructor.
- No published SKIF Ireland minimum time between kyu gradings was found.

## Run it

Open `index.html` in a browser. No build step, dependencies or tracking. Your selected grade, "next grading" and ticks live in your browser's localStorage.

An unofficial study aid. Check anything important with your instructor.

## Belt colours

Colours are the belt worn going into each grading, following Bushido Karate Club's labels: 9th Kyu white, 8th yellow, 7th orange, 6th green, 5th blue, 4th purple, 3rd 1st brown, 2nd and 1st Kyu 2nd or 3rd brown. Passing moves you to the next colour; passing 1st Kyu brings the black belt of 1st Dan. A first-time visitor opens on 4th Kyu.
