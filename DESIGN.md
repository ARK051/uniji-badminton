---
name: UNIJI Badminton
description: Courtside doubles schedules, scoring and standings
colors:
  red: "#c71728"
  hot: "#ff7825"
  ink: "#241f23"
  dim: "#696268"
  line: "#e7e3e2"
  tint: "#fff1eb"
  paper: "#faf9f8"
  white: "#ffffff"
typography:
  display:
    fontFamily: "Barlow, Impact, sans-serif"
    fontSize: "clamp(46px, 6vw, 78px)"
    fontWeight: 800
    lineHeight: 1.05
  heading:
    fontFamily: "Barlow, Impact, sans-serif"
    fontSize: "36px"
    fontWeight: 800
    lineHeight: 1.05
  result:
    fontFamily: "Barlow, Impact, sans-serif"
    fontSize: "26px"
    fontWeight: 800
    lineHeight: 1.05
  body:
    fontFamily: "Manrope, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.5
  label:
    fontFamily: "Manrope, Arial, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    lineHeight: 1.5
rounded:
  control: "9px"
  panel: "14px"
  cover: "16px"
spacing:
  controls: "7px"
  courts: "16px"
  columns: "36px"
components:
  primary:
    backgroundColor: "{colors.red}"
    textColor: "{colors.white}"
    rounded: "{rounded.control}"
    padding: "0 16px"
  secondary:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "0 16px"
  session-action:
    backgroundColor: "{colors.white}"
    textColor: "#ae1221"
    rounded: "{rounded.control}"
    padding: "0 21px"
    height: "48px"
  current-round:
    backgroundColor: "{colors.red}"
    textColor: "{colors.white}"
    rounded: "{rounded.control}"
    padding: "0"
    size: "44px"
  score:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "0"
    height: "54px"
  search:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "12px"
    width: "100%"
  current-page:
    textColor: "{colors.red}"
    height: "76px"
---

# Design System: UNIJI Badminton

## Overview

**Creative North Star: "The Matchday Programme"**

The session date leads in white on university red. Orange flight lines trace the shuttle across the cover.

Players scan the results between games. Keep names in sentence case and align scores on the right so a player can compare both sides at a glance.

**Key Characteristics:**

- Condensed uppercase dates and headings
- Tabular scores on white
- Orange markers beside winning scores

## Colors

University red marks the current page, selected round and winning score. Flight orange traces the shuttle and outlines partial rounds. Use peach for completed rounds and totals. White panels sit on warm paper with ink for names and muted ink for metadata.

## Typography

Barlow Condensed 800 ships under the family name Barlow. Use it for the date, headings and large results. Manrope carries names, controls and match details. Keep tabular numerals throughout.

## Layout

Center the dashboard at 92% width up to 1120px. Results and standings share a 1.32 to 1 grid with a 36px gap. At 950px the ratio narrows to 1.15 to 1 with a 22px gap. At 780px stack the panels and dock navigation below. At 570px constrain the date to 66% width. At 370px reduce cover padding to 16px.

## Elevation & Depth

Use thin dividers on flat surfaces. The score sheet sits over a translucent ink scrim. Keyboard focus adds a 3px white halo beneath a red outline.

## Shapes

Use 16px corners on the cover, 14px on panels and 9px on controls. Clip the flight illustration inside the cover.

## Components

- **Session cover** keeps a white action on the left and the shuttle on the right. The action shrinks from 48px to 44px on small phones.
- **Results** pair names with right-aligned scores. A pale peach row highlights first place in the standings.
- **Round selector** sticks above the courts. Use a check for completion and solid red for the current round.
- **Score entry** groups 54px controls with a red-bordered score. The sheet presents four columns of number keys.
- **Buttons** darken on red or warm to peach on white. Pressed buttons shift down 1px. Disabled buttons use 45% opacity.

## Do's and Don'ts

### Do:

- Do pair a red winning score with the orange triangle.
- Do leave room for the fixed navigation and phone safe area.

### Don't:

- Don't use colour alone to distinguish completed rounds.
- Don't replay the shuttle entrance when reduced motion is enabled.
