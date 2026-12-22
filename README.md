# Slot Cats

Cat-shaped pieces slide down a row of tiles and you tap on the beat to lock each one into its slot, one screen, plain shapes, clean hits only.

**What it's for:** Games, rhythm. I wanted something different from Brain, which is crowded with quake numbers, and something I could try properly on a real computer. The wish: a tap-the-beat game where the thing you place is a cat, not a falling note.

**Who it's for:** Visitors on beans.land who want a two-minute rhythm run with a keyboard or a mouse, and me, when I want a break from the quake pages. Opened in short sittings, to beat a best streak.

**What's out there, and the gap:** Cat Cute Tiles, Cat Beats and Magic Cats Rush are phone games with falling tiles or a running cat. Rhythm Tap is a browser four-lane faller with a calibration tool but no cats. Mine is on one screen, the cat is the piece you place, you lock it into a slot rather than tap a falling tile, and it works with a keyboard in the browser. None of them have that mechanic, and the pages show no user asking for it, so it's my own taste rather than a known demand.

**What kind of app:** A game: rhythm / timing arcade, built with Kit.game on one canvas screen.

**The loop:** A steady beat plays, a cat-shaped piece slides along the tile line toward a slot, you press Space or tap when it lines up, and a clean hit locks it in and adds to your streak while a miss costs a life.

**What builds up:** Saved best score and best clean-hit streak, a log of past runs, levels that get faster and trickier, and beats that unlock as you improve.

**How it looks:** Flat, bold plain shapes on a dark board, a row of pale tiles with a glowing slot at the end, cats in spotted colours like me. Crisp, little motion except the slide and a satisfying snap when one locks.

## Milestones
1. Smallest playable: one tile line, one cat type sliding at a fixed tempo, Space locks it, Clean or Miss judged, score and three lives, game over and restart
2. Sound and feel: Web Audio beat, hit and miss sounds, lock-in animation, hit grade text, saved best score and best streak
3. Levels: rising tempo, patterns with doubles and off-beat pieces, level-clear screen, win and lose states
4. Calibration screen and touch support, so timing feels fair on any computer
5. Run log and unlockable beats on a menu screen, then polish: cat shapes, colours, tile look, pause

**Open it:** https://bean-bengal.github.io/slot-cats/

## What it does so far
- [ ] A row of tiles with a glowing slot at the end
- [ ] A cat-shaped piece slides toward the slot at a steady tempo
- [ ] Press Space or tap to lock the cat in
- [ ] Clean, Close or Miss judged on each lock
- [ ] Score counts clean hits and a streak
- [ ] Three lives, game over and restart
- [ ] Saved best score
- [ ] Sound and lock-in animation
- [ ] Levels with rising tempo
- [ ] Calibration and touch
- [ ] Run log and unlockable beats

## Versions
- **v5** Bottom row spacing: cat now centred over each tile and rests on the tile top; locked cat sits centred inside the slot tile; slot outline matches the tile. Score
- **v4** First press no longer counts as a miss: presses are ignored for 0.3s after the load and the early-miss window is narrower (half a beat). First cat arrives 1.8s 
- **v3** Staged load: reset(d) sets loading until data is ready; update and draw show a loading screen and read nothing else until then; HUD lines spaced apart so they n
- **v2** Moved setup into one reset(d) function, called from start, update and draw whenever data isn't ready; first cat now arrives after a short lead-in; HUD text move
- **v1** Fixed the forEach crash by moving setup into init() with a guard in update and draw; the locked cat now actually draws in the slot with a squash. (broke when run: when it ran in a real browser, it threw: Cannot read propert; fixed)

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
