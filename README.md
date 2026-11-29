# UPDRAFT

A paper-plane glide through a twelve-room house.

You can only steer **left and right**, and you're always sinking. Floor vents lift you, ceiling vents push you down, and fans blow you sideways. Grab the stars and touch nothing else. Escape through the attic window.

## Controls

| Action | Keyboard | Touch | Gamepad |
|---|---|---|---|
| Steer | ← → or A D | Hold left / right half of the screen | Left stick or D-pad |
| Drift down | Let go | Let go | Let go |
| Pause | P or Esc | ⏸ button | Start |
| Sound | M | 🔊 button | — |
| Start / restart | Enter or Space | Tap | A or Start |

## Rooms

Front Hall · Living Room · Study · Kitchen · Pantry · Laundry · Dining Room · Library · Stairwell · Nursery · Bathroom · Attic

Hazards include candles, a pop-up toaster, a steaming kettle, a ceiling down-draft, a bouncing ball, sparking outlets, leaky pipes, shower drips, chandeliers and a hanging mobile. In the Library, a vent stays off until you hit the switch.

## Scoring

- Star: 100 · Alarm clock: 500 · First visit to a room: 50
- Paper plane pickup: +1 life
- Escape bonus: 1000 per plane left, plus 2000 for collecting all 29 stars

## Making rooms

Each room is plain data in `HOUSE()` near the top of the script. Rooms are 960 × 600, with the ceiling at y = 28 and the floor at y = 560. Item types include `vent`, `cvent`, `fan`, `table`, `box` (counter, cabinet, bookcase, couch, washer, dryer, crib, tub, crate, step, blocks), `shelf`, `lamp`, `chandelier`, `candle`, `toaster`, `kettle`, `drip`, `outlet`, `ball`, `switch`, `star`, `paper`, `clock` and `exit`. Add `#room5` to the URL to start in a given room.

Every room was checked with a search bot that flies the game's own physics. Each room can be cleared from its spawn point and from any entry height, and every pickup can be collected and still lead to an exit.

## Credits

UPDRAFT is an original game inspired by the classic Macintosh paper-plane games of the late '80s and '90s. All code, art, rooms and sounds are original. The graphics are drawn in code and the sound is synthesized with Web Audio.

## License

MIT. See `LICENSE`.
