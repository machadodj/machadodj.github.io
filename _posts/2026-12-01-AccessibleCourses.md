---
title: "Making Programming I and II Accessible, Beyond What the Rules Require"
description: "How Canvas, videos, and class materials are built for Spring 2027 in our bioinformatics programming courses, and why this work started with blind and low-income students in Brazil."
tags:
  - teaching
  - accessibility
  - Canvas
  - programming
  - education
  - bioinformatics
author: Denis Jacob Machado
member: Denis_Jacob_Machado
---

{% include link.html link="support" text="Support Us" icon="fas fa-heart" style="button" %}
{:.center}

# I have done this work before

From 2004 to 2009 I built *Educação para Todos* (Education for All) in São Vicente, São Paulo, Brazil. The project helped low-income students and blind students prepare for the *vestibulares*, the Brazilian university entrance exams. It worked well, and I am proud of it. I taught mostly biology, chemistry, physics, and mathematics. I combined audio and braille materials, because a student who cannot see a page needs the same content and the same practice as everyone else.

In 2010 my alma mater and the mayor's office absorbed the project. That change let me move to the city of São Paulo, where I was doing my Master's studies.

Today I teach bioinformatics programming at UNC Charlotte. My approach now relies much more on digital and computer resources, but the principle has not changed. Every student gets the same content at the same time, and no one waits for a special copy.

## The rule is the floor

UNC Charlotte University Policy 319 requires web content and course materials to meet WCAG 2.1 Level AA. We treat that standard as the minimum. This post describes what we added for Programming I (BINF 6111, BINF 8111, and the cross-listed codes) and Programming II (BINF 6112 and BINF 8112) in Spring 2027. Both courses are listed on the [education page](https://phyloinformatics.com/education/).

## Canvas

- Course content lives in Canvas pages and not in attached PDFs. Canvas can check a page, and it cannot check most attachments.
- I run UDOIT, the Canvas accessibility checker, after every major edit. On 27 and 28 November 2026, Programming I scored 99 percent and Programming II scored 100 percent. Neither course had an error. The bar for the University's Digital Accessibility Champion certificate is 90 percent.
- UDOIT lists one suggestion for each embedded video, because it cannot inspect video. Programming I has 75 of them. Captions and transcripts carry that check.
- Each scan leaves a dated report in the course files.

## Videos

Programming I has 75 short videos. We built them so that someone who only listens can follow everything.

- An automated voice reads the slides, and the first slide of every video says so. One voice runs through all 15 modules. When a sentence is wrong, I fix the script and rebuild the video.
- A text band under each slide shows exactly what the voice says.
- Each video also carries a caption track in Canvas and a transcript.
- The narration explains every image, diagram, table, and line of terminal output. It reads code aloud so a listener can rebuild it. It names each symbol and says each indentation.

## Class materials

- Beamer slides cannot be tagged for screen readers. So every Programming II deck and lab has a text version as a tagged PDF, an HTML page, and a Markdown file. Slide titles become headings. Code and its output stay as text. Each figure has a description. The Markdown becomes a Canvas page after each class.
- We measured the contrast of every color pair. No text falls below 4.5 to 1. Niner Gold never sets text on white.
- Plots use grayscale with marker shapes and line styles, so color never carries meaning alone. Every figure has alt text.
- The public syllabi are tagged PDFs with bookmarks.
- All class materials are public on [GitLab](https://gitlab.com/phyloinformatics/pythonforbinf). Anyone can read them, reuse them, and tell us what is broken.

## What is still open

The Beamer slides themselves stay untagged. I plan to test the new LaTeX `ltx-talk` class once my LaTeX installation supports it. Until then, the text version is the accessible copy of every deck.

If you teach a technical course and want to adapt any of this, write to me through the [contact page](https://phyloinformatics.com/contact/).
