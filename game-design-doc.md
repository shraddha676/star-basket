# Star Basket: Game Design Document (v0.1)

## 1. Pitch
Stars fall from the sky. Slide your basket under them to catch as many as you can before you miss three. One mechanic, one decision per moment: where to stand.

## 2. Audience
Casual players aged 8 and up, on desktop or phone, who want a 2 to 3 minute round with no tutorial text.

## 3. Goal
Catch 10 stars before you lose all 3 lives.

## 4. Core Loop
1. A star spawns at a random x-position at the top.
2. It falls at a set speed.
3. The player moves the basket left or right to meet it.
4. Catch: +1 score and a "+1" popup. Miss: lose 1 life and the screen flashes red.
5. Speed and spawn rate increase with score, so the round gets harder.
6. Round ends on win (10 caught) or loss (0 lives).

## 5. Rules
- Basket moves horizontally only and stays inside the screen.
- A star counts as caught when it overlaps the basket's top edge.
- A star that passes the bottom of the screen costs 1 life.
- Fall speed rises by a small amount per catch. Spawn interval shortens as score rises, with a floor so it never becomes impossible to read.
- Starting lives: 3. Win score: 10.

## 6. Controls
| Input | Action |
|---|---|
| Left / Right arrow, or A / D | Move basket |
| On-screen ◀ / ▶ (touch) | Move basket while held |
| P | Pause / resume |
| R | Restart round |

## 7. Screens and Feedback States
- **Play screen:** Score and lives at top, basket at bottom, falling stars.
- **Catch feedback:** Star disappears, "+1" floats up and fades.
- **Miss feedback:** Brief red screen flash, lives counter drops.
- **Paused:** Dimmed overlay with "Paused. Press P to resume."
- **Win:** Overlay "You caught 10 stars!" with restart prompt.
- **Lose:** Overlay "Out of lives" with restart prompt.

## 8. Scope (Prototype)
- In: core loop, lives, score, win and lose, pause, restart, placeholder shapes, touch buttons.
- Out for now: sound, menus, saved high score, art, levels. These belong to later tasks.

## 9. Placeholder Art
Basket is a yellow trapezoid. Stars are green circles. Background is dark navy. Replace with sprites later without changing rules.

## 10. Playtest Plan
- Participants: 3 people who have not seen the game.
- Give no instructions. Watch whether they understand the goal within 30 seconds.
- Record: time to first catch, number of misses, whether they ask how to play, and whether they want to play again.
- Change one thing per iteration (for example, slower starting speed) and retest.

## 11. Open Questions
- Is 3 lives too punishing for young players?
- Does the "+1" popup give enough feedback, or does a sound cue need to be added?
