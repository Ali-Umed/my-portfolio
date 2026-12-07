---
title: "PhotoCraft Photo Compositing with Code"
published: 2026-12-08
draft: false
description: "A Claude skill that edits and composites photos in PhotoCraft with code. Episode 8 of my series \"One car, 17 apps\": one prompt puts a hypercar into a real photo of a foggy mountain road, and one change on the Fog layer rolls the fog in. Here is the skill, the prompt, and the files."
image: "/images/skills/photocraft-ep08/cover.jpg"
tags: ["PhotoCraft", "Photo", "Compositing", "Prompt", "YouTube"]
category: "Claude Skill"
download: "https://github.com/Ali-Umed/my-portfolio/releases/download/skills/photocraft.zip"
---

## What it does

This skill lets Claude edit photos in **PhotoCraft**, a Photoshop-style editor from the ArtCraft suite.

Claude does not click around the app. It builds the image as commands with `photocraft-cli`: placing pictures,
named layers, masks, gradients, adjustment layers clipped to one layer, blur, noise and colour sampling. You get a
real `.pcraft` file where every layer is still editable, plus a full-size JPEG.

## Episode 8 of "One car, 17 apps"

In my YouTube series, Claude builds one piece of the Moon R1 hypercar with one Craft app per episode.
In Episode 8, one prompt puts the painted car from Episode 6 into a real photo of a foggy mountain road. The video
shows the real Claude session, start to finish.

<div class="aspect-video w-full not-prose">
  <iframe class="w-full h-full rounded-xl" src="https://www.youtube-nocookie.com/embed/ToF_AmLDhIo" title="Episode 8: PhotoCraft" loading="lazy" allowfullscreen></iframe>
</div>

[Watch on YouTube](https://youtu.be/ToF_AmLDhIo) · [The Short](https://youtube.com/shorts/J6Ok860MOME) · [Episode 7](https://youtu.be/Tw1iLZq5ou8) · [Episode 6](https://youtu.be/_PcE42gnBzQ) · [Series trailer](https://youtu.be/re2fNLxR4pA)

## The prompt

```text
Put the Moon R1 into a real photo in PhotoCraft, using photocraft-cli.
fog-road.jpg is a real photo of a foggy mountain road. moon-r1-cutout.png is the painted car from Episode 6, already cut out.
Place the car on the road so it looks like it was really there: the right size and position for the road, a contact shadow under the tyres, and its colour and contrast matched to the misty light.
Put the fog that sits between the camera and the car on its own layer named Fog, so how thick the fog is can be changed later with one command.
Keep every part on its own named layer. Save moon-r1-fog.pcraft and export moon-r1-fog.jpg at full size.
Only photocraft-cli is allowed here: call it as plain photocraft-cli, from this folder.
```

## What Claude did

- Joined commands needed approval, so it changed plan and ran one command at a time.
- Measured the photo's own colours with the colour sampler: the fog, the road and the shadows.
- Placed the car at 56% in the left lane, then built nine named layers in one run: the car, three shadows, three
  colour-match adjustments clipped to the car, and the Fog layer.
- Looked at a close-up, saw the first grade was washed out, and rebuilt it.
- Was honest at the end: from a distance it sits in the photo, but up close the car still looks like a computer model.

<img src="/images/skills/photocraft-ep08/replay.jpg" alt="The replayed Claude session" loading="lazy" class="rounded-xl w-full not-prose" />

<img src="/images/skills/photocraft-ep08/sheet.jpg" alt="The Moon R1 on a foggy mountain road" loading="lazy" class="rounded-xl w-full not-prose" />

## The best part: what if the fog rolled in?

It is a real layered file, not a flat picture, and the fog lives on its own layer. One change on the Fog layer, and
the fog rolls in over the whole road while the car stays exactly where it was.

| | Before | 1 change |
|---|---|---|
| Fog layer | 16% | 90% |
| Fog covers | The car | The road |

Nobody painted the fog by hand.

<img src="/images/skills/photocraft-ep08/after.jpg" alt="The same photo after the fog rolled in" loading="lazy" class="rounded-xl w-full not-prose" />

## What is inside the skill

- **SKILL.md**: how Claude edits, composites and checks photos with `photocraft-cli`, including this episode's
  lessons (colour sampling, clipped adjustments, layer masks, gradients on a mask).
- **examples/episode-08**: the prompt, `fog-road.jpg`, `moon-r1-cutout.png`, Claude's build commands, the finished
  `moon-r1-fog.jpg` and `fog-rolls-in.txt`, the one change that rolls the fog in.

## How to install

**Claude Code:** unzip and copy the folder to `~/.claude/skills/photocraft/`.

**Claude apps:** upload the zip under Settings → Capabilities → Skills.

**Needs:** PhotoCraft with `photocraft-cli`.

Road photo: Alice Kotlyarenko on Unsplash (Unsplash License).

Then ask Claude for a photo edit, for example: *"Put this product photo on a marble table in PhotoCraft, with a soft shadow, and keep every part on its own layer."*
