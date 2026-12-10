---
title: "FigCraft App Design with Code"
published: 2026-12-10
draft: false
description: "A Claude skill that designs app screens in FigCraft with code. Episode 9 of my series \"One car, 17 apps\": one prompt designs a hypercar's companion app, and one command switches all three screens to light mode. Here is the skill, the prompt, and the files."
image: "/images/skills/figcraft-ep09/cover.jpg"
tags: ["FigCraft", "UI Design", "App", "Prompt", "YouTube"]
category: "Claude Skill"
download: "https://github.com/Ali-Umed/my-portfolio/releases/download/skills/figcraft.zip"
---

## What it does

This skill lets Claude design app and web screens in **FigCraft**, a Figma-style design app from the ArtCraft suite.

Claude does not click around the app. It builds the design as commands with `figcraft-cli`: frames, auto layout,
text, vectors, placed images, colour variables with modes, and a design check. You get a real `.figcraft` file where
every layer and colour is still editable, plus PNG exports of each screen.

## Episode 9 of "One car, 17 apps"

In my YouTube series, Claude builds one piece of the Moon R1 hypercar with one Craft app per episode.
In Episode 9, one prompt designs the car's companion app from the logo of Episode 3, the photo of Episode 8 and the
spec sheet of Episode 1. The video shows the real Claude session, start to finish.

<div class="aspect-video w-full not-prose">
  <iframe class="w-full h-full rounded-xl" src="https://www.youtube-nocookie.com/embed/k8glLfPu6vQ" title="Episode 9: FigCraft" loading="lazy" allowfullscreen></iframe>
</div>

[Watch on YouTube](https://youtu.be/k8glLfPu6vQ) · [The Short](https://youtube.com/shorts/G2narwk4hGI) · [Episode 8](https://youtu.be/ToF_AmLDhIo) · [Episode 7](https://youtu.be/Tw1iLZq5ou8) · [Series trailer](https://youtu.be/re2fNLxR4pA)

## The prompt

```text
Design the Moon R1 companion app in FigCraft, using figcraft-cli.
moon-logo.svg is the car's logo from Episode 3, moon-r1-fog.jpg is the car on a real road from Episode 8, and moon-spec.pdf is its spec sheet from Episode 1.
Make three phone screens (390 x 844): Home (the photo, the logo, charge and range, an Unlock button), Specs (four key numbers from the spec sheet), and Paint (choose the car's colour).
Bold and flat, no gradients or shadows: one orange #FF5A1F for the main action on each screen.
Put every colour in one variable collection with two modes, Dark and Light. Design in Dark, so the whole app can switch to Light with one command.
Save moon-app.figcraft and export each screen as a PNG.
Only figcraft-cli is allowed here: call it as plain figcraft-cli, from this folder.
```

## What Claude did

- Read the logo, the photo and the spec sheet, and picked the logo version that fits a dark screen.
- Ran a small test build first. It failed twice (a wrong setting name, and a picture asked to hold other layers);
  Claude fixed both from the error messages.
- Built Home, Specs and Paint with one orange per screen, and every colour as a variable with Dark and Light modes.
- FigCraft's design check scored it 88 (spacing off the 4-pt grid, too many font sizes). Claude fixed both and got 90.
- Looked at each screen up close and made the paint swatch names smaller so they don't touch their tile edges.

One fix after the session: Claude put dark text on the orange buttons. My rule is white text and icons on orange or
black buttons, so one colour variable was changed in both modes (`white-button-text.json` in the zip).

<img src="/images/skills/figcraft-ep09/replay.jpg" alt="The replayed Claude session" loading="lazy" class="rounded-xl w-full not-prose" />

<img src="/images/skills/figcraft-ep09/sheet.jpg" alt="The Moon R1 app: Home, Specs and Paint" loading="lazy" class="rounded-xl w-full not-prose" />

## The best part: what if it was in light mode?

It is a real design file, not a picture, and every colour is a variable. One command switches the mode, and all
three screens turn light at once. Every layout stays exactly where it was.

| | Before | 1 command |
|---|---|---|
| Mode | Dark | Light |
| Screens changed | 0 | 3 |

Nobody repainted a single layer.

<img src="/images/skills/figcraft-ep09/after.jpg" alt="The same three screens in light mode" loading="lazy" class="rounded-xl w-full not-prose" />

## What is inside the skill

- **SKILL.md**: how Claude designs, checks and exports screens with `figcraft-cli`, including this episode's
  lessons (variable modes, placed images, centring checks, white labels on orange and black buttons).
- **examples/episode-09**: the prompt, the three inputs, Claude's own build scripts, `moon-app.figcraft`, the Dark
  and Light PNGs, `light.json` (the one-command switch) and `white-button-text.json`.

## How to install

**Claude Code:** unzip and copy the folder to `~/.claude/skills/figcraft/`.

**Claude apps:** upload the zip under Settings → Capabilities → Skills.

**Needs:** FigCraft with `figcraft-cli`.

Then ask Claude for a design, for example: *"Design a three-screen coffee shop app in FigCraft with Dark and Light modes, and export each screen."*
