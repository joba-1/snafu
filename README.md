# SNAFU

A two-player snake duel with the look and feel of a TRS-80 Model III game.
It is a single self-contained file: open `index.html` in any browser.

![Title screen](screenshots/title.png)

| A round in progress | Result box with the score |
| --- | --- |
| ![Two snakes among dots and walls](screenshots/play.png) | ![Result box after a round](screenshots/result.png) |

## Look

- The screen is the Model III's 128×48 block-graphics grid, one colour of
  white phosphor on black, as on the original.
- Text uses a 5×7 dot font in the 64×16 text grid.
- The result box is drawn with TRS-80 graphics characters 128–191.
- Scanlines and a slight glow give it a monitor feel.

## How it plays

- The whole screen has a white frame. Each player starts as one dot near the
  middle of their half, pointing in a random direction.
- **W A S Y** steers player 1 and **I J K M** steers player 2. On a US keyboard
  player 1's lower key is Z, because the game reads key positions, not letters.
- **C** on the title screen lets a player choose other steering keys (in
  2-player mode, press 1 or 2 first). Press the keys for up, down, left and
  right in turn. **ESC** cancels, and **BACKSPACE** puts all keys back to the
  defaults. Any key works except ESC, SPACE, BACKSPACE, a key already in use
  and the function keys.
- Snakes move at a constant speed and grow with every step; the tail never
  disappears. As on the original, they move equally fast across and up or
  down the screen: a block pixel is twice as tall as it is wide, so a
  vertical step takes twice as long as a horizontal one.
- Crashing into the frame, a dot, a wall or any snake ends the round, and the
  other player is shown as the winner. If both crash in the same step, it's a
  draw.
- Turning back the way you came runs into your own body and kills you.
- **P** switches between 2 players and 1 player against the computer. In
  1-player mode you steer the left snake and the computer drives the right
  one. Like the original's, it is not clever: it goes straight until it has
  to turn to avoid a crash, and now and then turns at random. The result box
  keeps the score, you against the computer.
- **1–9** sets the speed, from about 5 horizontal steps per second (kid speed)
  to about 70 (you can't react before the first obstacle).
- **O** cycles the obstacles: none, dots, walls, or dots plus walls. Walls are
  short and straight, and the area around each start point stays clear.
- **SPACE** starts a new round. After pressing it, the start dots blink for one
  second before the snakes move.
- **ESC** goes back to the title screen and resets the score.
- **P**, **1–9** and **O** work on the title screen and in the result box.

## Extras beyond the original

- The crash point blinks for one second before the result box appears.
- The result box shows a running score, and sits at the top, middle or bottom
  of the screen so it hides as little of the snakes as possible.
- Up to three key presses are buffered per player, so quick double turns still
  work at speed 9.
- Steering keys can be changed, for example to the arrow keys or the numpad.
- Number of players, speed, obstacle settings and steering keys are remembered
  in the browser.

See [SPEC.md](SPEC.md) for the original game description and the changes made
to it.
