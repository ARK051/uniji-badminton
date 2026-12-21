# Product
<!-- impeccable:product-schema 1 -->

## Platform
web

## Users
UNIJI badminton players follow doubles rounds on their phones. The organiser records scores courtside.

## Product Purpose
Find the next court, follow results and review individual match histories across sessions.

## Operating Context
GitHub Pages serves one static file. Supabase provides public scores, authenticated writes and realtime updates. Preserve local caching, offline edits and downloadable results.

## Capabilities and Constraints
First to 15. Rank by points, wins, difference and name. Keep the existing final-only nine points per missing match pending confirmation. Zayan and Zayyan share the name Zayyan.

## Brand Commitments
UNIJI badminton uses university red, white and orange.

## Evidence on Hand
The three December 2026 schedules in index.html and the organiser's project notes.

## Product Principles
Keep scoring fast on a phone. Separate scheduled games from valid results. Keep player records traceable to individual courts and dates.

## Session administration
The organiser opens New session from Session or Admin. Drafts autosave to the current browser. Select players, add names, generate a rotation or assign courts manually, and review each round before publishing. The rotation prioritises fewer games and longer rests, then avoids repeated partners where possible. It does not estimate skill or guarantee equal matches. Match types are editable.

The current version supports one session per date, with each new date later than the last. Publishing requires an internet connection and a fully synced, ended previous session. It starts scoring immediately. The organiser can edit unscored matches in the live session, add players or replace a departing player starting at a selected round. Any entered score, including zero, locks that court in the lineup editor. Review changes before saving. Use one scoring device at a time, since offline edits on another device cannot be checked until they sync. Ending a session locks scoring for the organiser and viewers. The app has no reopen or clear action for a finished session. Offline scores entered before ending upload before the end marker. If the server already has final results, those take precedence over unsent changes. Each session supports 4–80 players, 1–99 rounds and 1–20 courts. Each active court requires four distinct players, and a player can appear only once per round.

### Storage
The existing Supabase scores table enforces the same write policies for schedules and scores. Session definitions use reserved session IDs beginning with `schedule-v1/`. An insert includes a unique dated marker and ordered parts of a compact UTF-8 JSON schedule encoded in Base64. These are public records. Never store private information in player names. The marker and its parts use round 100 and court 20 outside the game namespace. Score writes and clears use an exact ISO date. Include the reserved rows when backing up the table. A lineup update inserts a new, numbered schedule snapshot. The latest complete revision is used for the existing date. The app checks for newer scores before publishing and leaves the score rows intact.

## Player charts
The score chart compares both teams in each completed match. The margin chart places wins above zero and losses below. Match numbers follow chronological order within the chosen date range. The outcome selector filters the match list independently.
