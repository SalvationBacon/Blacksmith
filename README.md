# Ember & Anvil

A single-file mobile web game about hand-forging. Open `index.html` in a browser. There's no build step and nothing to install.

**Orders:** pick a dagger, a hatchet or a sickle, then match its chalk drawing: iron parts forged by hand, ash parts sawn to size, riveted together.

- **Move** pieces by dragging them. **Turn** a piece with the knob above it, or twist with two fingers (right-drag with a mouse).
- **Heat** the iron once by holding it in front of the fire until it glows. It stays hot while you work, but cools when you lay it on the board to check the fit (set `stayHot: false` to make it cool everywhere).
- **Forge:** stand the hot metal on the anvil, grab the hammer and swing it down. Everything under the hammer face presses down flat and the metal spreads out sideways evenly, and faster swings move more. Lay the bar on its side and work along the top to draw it out longer.
- **Bend** by letting part of the bar hang past the edge of the anvil and striking the overhang. Bend a little, slide it along and bend again to make a curve.
- **Check** by laying pieces on the board. Accuracy shows at the top.
- **Saw** the branch: rest the blade on the wood and drag back and forth until it cuts through.
- **Grind** the edge by pressing the blade against the stone.
- **Rivet** where the grip and blade overlap, then hand it over.

All tuning values are in the `CONFIG` object at the top of the game script. You can also override any of them from the URL, for example `index.html?hammerPower=5&coolRate=0.03`.

Earlier versions are kept in `prototypes/`, and the concept page is in `concepts/`.
