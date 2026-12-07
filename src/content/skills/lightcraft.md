---
title: "LightCraft Photo Shoots with Code"
published: 2026-12-07
draft: false
description: "A Claude skill that develops and organizes photos in LightCraft with code. Episode 7 of my series \"One car, 17 apps\": one prompt develops a six-photo hypercar shoot with one shared look and the true brand orange, and one setting turns the whole shoot black and white. Here is the skill, the prompt, and the files."
image: "/images/skills/lightcraft-ep07/cover.jpg"
tags: ["LightCraft", "Photo", "Lightroom", "Prompt", "YouTube"]
category: "Claude Skill"
download: "https://github.com/Ali-Umed/my-portfolio/releases/download/skills/lightcraft.zip"
---

## What it does

This skill lets Claude develop and organize photos in **LightCraft**, a Lightroom-style app from the ArtCraft suite.

Claude does not click around the app. It works with `lightcraft-cli`: imports, white balance, tone, the colour mixer,
presets, crops, virtual copies, batch export and contact sheets. You get a real LightCraft library where every edit
is still live, plus the exported photos for the web and Instagram.

## Episode 7 of "One car, 17 apps"

In my YouTube series, Claude builds one piece of the Moon R1 hypercar with one Craft app per episode.
In Episode 7, one prompt develops six studio shots of the painted car from Episode 6 like a real photo shoot. The
video shows the real Claude session, start to finish.

<div class="aspect-video w-full not-prose">
  <iframe class="w-full h-full rounded-xl" src="https://www.youtube-nocookie.com/embed/Tw1iLZq5ou8" title="Episode 7: LightCraft" loading="lazy" allowfullscreen></iframe>
</div>

[Watch on YouTube](https://youtu.be/Tw1iLZq5ou8) · [The Short](https://youtube.com/shorts/91OL4UWr0M4) · [Episode 6](https://youtu.be/_PcE42gnBzQ) · [Episode 5](https://youtu.be/k2PaWwfpDEk) · [Episode 4](https://youtu.be/NJ0bcjItuYA) · [Series trailer](https://youtu.be/re2fNLxR4pA)

## The prompt

```text
Develop the Moon R1 photo shoot in LightCraft, using lightcraft-cli.
The shoot folder has six studio shots of the car from Episode 6. Give all six one shared look: clean and punchy, the Moon Orange true to #FF5A1F, deep blacks, no heavy vignette. Crop each one so the car fills the frame.
Save the look as a preset named Moon Studio, so it can be applied or changed for every photo at once.
Export full-size JPEGs into a developed folder, Instagram 4:5 versions (1080x1350) into an instagram folder, and a contact sheet contact-sheet.jpg.
Only lightcraft-cli is allowed here: call it as plain lightcraft-cli, from this folder.
```

## What Claude did

- Looked at the shoot: the car small in each frame, the light flat.
- The first pass barely changed the paint; the orange still read too red.
- Measured the colour with a colour picker and pushed the orange in the colour mixer: hue 36°, right next to the
  brand orange.
- Saved the look as one preset, **Moon Studio**, without crops, so every photo keeps its own framing.
- Hit a wall: the contact sheet only exports as PDF. It turned six photos into twelve (virtual copies cropped 4:5
  for Instagram), checked the two widest cars, and rendered LightCraft's own photo grid as the contact sheet.
- About seven minutes, one prompt, no clicks.

<img src="/images/skills/lightcraft-ep07/replay.jpg" alt="The replayed Claude session" loading="lazy" class="rounded-xl w-full not-prose" />

<img src="/images/skills/lightcraft-ep07/sheet.jpg" alt="The six developed photos of the Moon R1" loading="lazy" class="rounded-xl w-full not-prose" />

## The best part: what if it was black and white?

It is a real photo library, with every edit still live. One setting, synced to every photo, and all six turn black
and white at once. Every crop stays exactly where it was.

| | Before | 1 setting |
|---|---|---|
| Treatment | Colour | Black and white |
| Photos changed | 0 | 12 |

Nobody edited a single photo by hand.

<img src="/images/skills/lightcraft-ep07/after.jpg" alt="The same shoot in black and white after one setting" loading="lazy" class="rounded-xl w-full not-prose" />

## What is inside the skill

- **SKILL.md**: how Claude develops, crops, exports and checks photos with `lightcraft-cli`, including this episode's
  lessons (measuring a brand colour, presets without crops, virtual copies for a second crop set, synced treatments).
- **scripts, templates, references**: a runner, a critic that scores every export, tested looks and export presets.
- **examples/episode-07**: the prompt, the six studio shots, the developed and Instagram sets, the contact sheet,
  the Moon Studio preset and `bw.txt`, the one-setting black and white change.

## How to install

**Claude Code:** unzip and copy the folder to `~/.claude/skills/lightcraft/`.

**Claude apps:** upload the zip under Settings → Capabilities → Skills.

**Needs:** LightCraft with `lightcraft-cli`.

Then ask Claude for a photo job, for example: *"Develop these twenty wedding photos with one warm film look, crop them for Instagram, and make a contact sheet."*
