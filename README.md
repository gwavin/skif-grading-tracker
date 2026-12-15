# SKIF Ireland grading tracker

A simple, no-dependency website that shows what's coming up for the next SKIF Ireland karate grading and exactly what's required, in plain English.

**Live site:** https://gwavin.github.io/skif-grading-tracker/

## What it does

- **My current grade** picker (saved in your browser). It starts on "Not graded yet (beginner)".
- **Next grading** card with the kihon, kata and kumite required, plus a brief look at the grading after it.
- **Practice ticks** for each item of the next grade (saved in your browser).
- **How the grade names work**: kyu counts down from 9th Kyu (beginner) to 1st Kyu, then dan (black belt) counts up from 1st Dan.
- **Full syllabus as shared**: every grade in the PDF's order and wording, with the shared 9th/8th Kyu and 2nd/1st Kyu rows kept together and their differences spelled out.
- **Kumite sequences**: the numbered Gohon, Sanbon, Kihon Ippon and Jiyu Ippon sequences from the Kumite Syllabus pages, linked from each grade's kumite.
- **Glossary** of the Japanese terms used in the syllabus.

## What the source PDF does not say

The SKIF Ireland grading syllabus PDF gives no belt colours, minimum training times or grading dates, so this site shows none. Belt colours vary by club, so check with your instructor.

A couple of lines in the PDF are ambiguous and are flagged on the site as written: the 9th/8th Kyu shared kumite, and the 3rd Kyu "Examiner choice from No.1-4".

## Run it

Open `index.html` in a browser. There's no build step, no dependencies and no tracking. Everything is stored in your browser's localStorage.

This is an unofficial study aid. The syllabus text is transcribed from the PDF, so check anything important with your instructor.
