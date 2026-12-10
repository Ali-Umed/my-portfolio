---
title: "My Design Style: Bold, Flat, Never AI Slop"
published: 2026-12-10
draft: false
description: "A Claude skill that gives Claude my design taste for every project: apps, websites, posters, slides, documents, thumbnails and videos. It has no fixed colours: you pick the brand colour, and the skill puts it in the right place. Here is why it is useful, and the skill."
image: "/images/skills/my-design-style/cover.jpg"
tags: ["Design", "UI", "Bold design", "Claude Skill"]
category: "Claude Skill"
download: "https://github.com/Ali-Umed/my-portfolio/releases/download/skills/my-design-style.zip"
---

## What it does

When you ask an AI to design something, you often get the same look: glowing cards, gradient buttons, shadows
under everything, five accent colours, ALL CAPS labels and emoji for icons. People call it **"AI slop"**. It looks
generic, and it makes every screen shout at once.

This skill teaches Claude my design taste instead: **bold, flat and human-made**. Solid colours, heavy plain type,
big rounded shapes, and **one** strong colour for the one thing that matters on each screen.

## Without and with the skill

The same three designs, made without the skill (left) and with it (right). Both sides have exactly the same
words, numbers and buttons: the skill does not add or remove anything, it only makes the same thing look designed.
Everything on the left is what the skill removes: glows, drop shadows, neon borders, gradients, dark text on coloured buttons, five colours fighting,
coloured text, boxes the same colour as their card, ALL CAPS and emoji.

<img src="/images/skills/my-design-style/before-after-app.jpg" alt="An app screen without and with the skill" loading="lazy" class="rounded-xl w-full not-prose" />

<img src="/images/skills/my-design-style/before-after-poster.jpg" alt="A poster without and with the skill" loading="lazy" class="rounded-xl w-full not-prose" />

<img src="/images/skills/my-design-style/before-after-slide.jpg" alt="A slide without and with the skill" loading="lazy" class="rounded-xl w-full not-prose" />

<img src="/images/skills/my-design-style/slop-vs-bold.jpg" alt="What the skill removes and what it keeps" loading="lazy" class="rounded-xl w-full not-prose" />

## Why it is useful

**1. Your colours, never mine.** The skill does not contain a brand colour. It talks about the *action colour*:
whatever colour you choose for your project. Orange, blue, green, purple: the skill only decides **where** it goes.
So anyone can use it, for any brand.

<img src="/images/skills/my-design-style/any-colour.jpg" alt="The same design with an orange, a blue and a green action colour" loading="lazy" class="rounded-xl w-full not-prose" />

**2. The right colour in the right place.** It has a simple table Claude follows every time:

| Place | Colour | Text on it |
|---|---|---|
| The one thing to do (main button, active tab, Subscribe) | Your action colour | White |
| Headers, title blocks, dark buttons | Near-black | White |
| Other buttons and chips | White or grey | Dark |
| Cards | One solid step away from the page | Same as the page |
| Photos and products | Their own real colours | — |

**3. Rules that came from real mistakes.** Every rule in it is something I had to correct by hand in my own
projects (app screens, posters, slides, thumbnails and videos):

- **White text on coloured and black buttons, always.** Claude once put dark text on coloured buttons in an app
  design. Now it can't happen: the label gets its own white colour in every theme.
- **The action colour on one or two things only.** When everything is orange, nothing stands out.
- **No coloured text, no pale washes, no see-through colour.** Solid colours only.
- **A box never has the same colour as what it sits on.** This is the most common AI mistake in dark mode.
- **Old logos never come back** after a rebrand.

**4. Every kind of project.** Not only websites and app screens. The same rules work for mobile apps,
games, dashboards, posters, slides, documents, spreadsheets, PDFs, social posts, YouTube thumbnails, video titles
and end screens.

**5. It checks before it shows you.** Before showing a design, Claude renders it, counts the action colour, reads
the text colour on every coloured button, checks contrast, and looks at it small, the way people see it on a phone.

## How to use it

Install it, then ask Claude for any design as usual. For example:

```text
Design a three-screen coffee shop app. Our brand colour is deep green.
```

```text
Make a poster for our book fair. Use our blue as the main colour.
```

If you don't say a colour, Claude asks you, or suggests two or three palettes for you to pick.

## How to install

**Claude Code:** unzip and copy the folder to `~/.claude/skills/my-design-style/`.

**Claude apps:** upload the zip under Settings → Capabilities → Skills.

It works well with the other skills on this page: they make the file, and this skill makes it look designed by a
person.
