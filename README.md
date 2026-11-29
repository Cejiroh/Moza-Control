# Moza Controls (mkw-recomp mod)

Makes your MOZA wheel, pedals and buttons work in mkw-recomp from a mapping you set up yourself, instead of the game's
own wheel settings. It also works with other racing wheels (see "Another wheel").

While the wheel is connected, it **is** player 1's controller:

| Wheel | Game |
|---|---|
| Steering (two half axes, or one axis) | Left stick |
| Gas pedal (axis 2) | A (accelerate) |
| Brake pedal (axis 5) | B (brake / reverse) |
| Clutch pedal (axis 6) | ZL (item) |
| Wheel buttons 0-7 | A, B, X, Y, L, R, Minus, Plus |
| Hat switch | D-pad |

Everything can be changed on the mod's options page. With the wheel unplugged (or "Use the wheel" turned off) the
game's own controller input is untouched, so a keyboard or another controller works as before.

## What is on the page

- **Status**: one line each for the wheel, the steering axes, the centre, the maximum steering, the pedals, force feedback and
  the game's vibration, in plain words: green is fine, yellow needs something. *Write the status to the log* puts the lines
  in logs/mkw.log: send those if something does not work.
- **Guided setup** (4 short steps): the centre (wheel straight), the steering axes (Detect, turn left, then right), the
  maximum steering (hold the wheel at the angle that should be full) and a pedal check. Back, Next, Finish and Cancel; the rest
  of the page waits until it ends.
- **Basics and Advanced**: the page shows the basics (live input, steering, centre, maximum steering, buttons, instant pedals,
  force feedback tests, spring and hit strength, what the game receives). *Show advanced settings* adds the centre trim, dead
  zone, the time steering stays on after a pedal (default 4 s), the response curve, pedal feel, the wall and damper,
  re-reading the rest position and the reset (which asks before it resets).

## Install

1. Start mkw-recomp, open **Mods**, then **Installed**, then **Import zip** and choose `moza-controls.zip`
   (or **Import folder** and choose the `moza-controls` folder).
2. Turn the mod **on**. It is a native plugin (a `.dll`) that runs on your computer, so only turn it on if you trust
   where you got it.
3. Plug in the wheel, turn it on, and start the game.

## Set it up

Open the mod's **Options** button on the Mods page, or, while playing, the in-game menu's settings (F1), tab **Moza**.
The top line says which wheel it found (if not: check that the wheel is on and that Windows lists it).

1. **Live input** lists every axis with its value and a bar, the wheel buttons pressed and the hat. Move things to see
   which number each one is.
2. **Steering**: press **Detect** next to *Left axis*, then turn the wheel all the way left; do the same for *Right axis*
   (the button says "Turn the wheel..." while it listens). A wheel with two steering axes, like a MOZA R5, uses both.
   If turning both ways moves the same axis, it is detected and used as the whole steering. **Set maximum steering**: turn the wheel to the angle that should be full steering, hold it there and press the button. That angle becomes the maximum steering angle and the maximum of the axis, so they always match (until you do, about 180 degrees lock to lock is assumed). **Back to the default** undoes it. With force feedback
   on, a **wall** stands at the maximum angle: the wheel stops there, with a strength you set (0 turns it off). The wall is
   only on wheels that steer on one axis. **Set the centre now** (hold the wheel straight) saves the straight-ahead point and keeps it for the next start; a wheel
   button given **Centre wheel** in section 3 does the same, also while playing (the game never sees that button).
   *Forget the saved centre* goes back to reading it when the game starts.
   **Steering response** is a curve from the turn of the wheel to the kart's steering, like a force feedback curve:
   presets (Linear, S-curve, Soft centre, Very soft, Sharp centre) and a point for each 20% of the turn; the full turn is
   always full steering. *Steering centre trim* nudges the straight-ahead point (raise it if the kart drifts left on a straight wheel). *Read the wheel's rest position again* re-reads the pedals' and the wheel's rest while the game runs. *Reverse the steering*,
   and the dead zone are under it.
3. **Assign buttons**: one line per game button (A, B, X, Y, L, R, ZL, ZR, Plus, Minus, the stick clicks, D-pad), for each
   direction of the left and the right stick (up, down, left, right: a button or pedal gives a full push; the left stick's
   left and right replace the wheel's steering while held) and for **Centre wheel**.
   Each shows what presses it now ("Button 0", "Axis 2", "Button 0 + Axis 2", or "-"):
   - **Assign**: the button turns into **Cancel** and the line says "press a button or pedal...". Press a wheel button
     or push a pedal all the way down, and it is set, replacing what the line had.
   - **Add**: the same, but keeps what the line already has, so two inputs press the same game button.
   - **X**: clears the line.
   **Instant pedals** (on by default, set for each pedal on its own: gas, brake and clutch each have their own switch, sensitivity and resting foot zone): a pedal presses on the slightest push and lets go on the slightest release, wherever
   your foot is, so it can be tapped quickly without lifting off completely (like a keyboard's rapid trigger). *Instant
   sensitivity* (2%) is how far it must move. *Resting foot zone* (10%) is how far down a pedal must be before it does
   anything at all, so a resting foot presses nothing; change both to taste. With instant pedals off, the zone is a plain
   press point. Pedals are assigned like buttons: a pedal can press any game button, and the **Resting foot zone** says how far down it must be. A wheel button or pedal presses one game button: assigning it elsewhere moves it (the page says what it
   used to press).
4. **Force feedback**: the wheel's own effects through SDL: a centring spring and a damper, each with a strength, plus an
   overall strength. The game's own vibration (when Mario is hit, bumps or boosts) is caught as it is sent to the
   controller and played on the wheel as a thump, with its own **Hit and bump vibration strength**. The road itself and
   the kart's physics are not available to a mod, so only what the game vibrates for is felt. The page says whether the
   wheel accepted the effects and how many times the game has vibrated (the game sends "no vibration" all the time, which is not counted).
   **Test force feedback** pulls the wheel to the centre and thumps it for 2.5 seconds (let go of it); **Test hit** only
   thumps it. Both use the strengths you set and work with force feedback switched off, so you can tell whether the wheel
   accepts effects at all. mkw-recomp opens a wheel as a gamepad and SDL gives no
   force feedback through a gamepad, so the mod opens the wheel's force feedback device by name instead (the log lists the
   devices SDL sees: `moza controls: SDL lists ...`).
5. **What the game will receive** shows the steering, each pedal and the game buttons pressed, as the game sees them.

**The wheel controls** (at the top) picks the one player the wheel is: Player 1 by default. The mod only ever changes that
player's controls; every other player keeps whatever controller the game gave them. In two-player games, if the game
gives the wheel to player 2 itself (its own wheel mapping or `MKW_PAD_P2`), set this to Player 2 so the wheel is not
player 1 as well. The hit vibration follows that player's kart only.

Changes apply immediately, also while playing. **Reset everything to the defaults** puts the defaults back.

## Good to know

- **Start the game with the wheel straight and the pedals released.** The wheel's centre and each pedal's rest position are
  read when the game first sees the wheel. A pedal held down at that moment does nothing until you release it once.
  *Read the wheel's rest position again* redoes this later.
- **Your own layout is the default**: X = steering left, Y = steering right, Z = gas, Z rotation = brake, slider = clutch
  (as Windows' game controller test lists them). If Detect and Assign find different axis numbers on your wheel, they
  win: the defaults are only a starting point.
- **Pedals on their own USB cable** (not through the wheel base) show up as a separate device. This mod reads one device;
  connect the pedals to the base, as on a normal MOZA setup.
- **Another wheel**: the mod looks for a joystick with "moza" in its name. Change the `device` setting (in
  `mod-settings/moza-controls.ini` in your player folder) to part of your wheel's name, for example `g29`.
- **Force feedback** is the three wheel-side effects above, not the game's own (the game's rumble goes to gamepads only).
- The log (`logs\mkw.log`) has lines starting `moza controls:` saying which wheel it found and each axis' rest value.
