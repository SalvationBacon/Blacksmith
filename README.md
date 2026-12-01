# Ember & Anvil

A single-file mobile web game about hand-forging a dagger. Open `index.html` in a browser. There's no build step and nothing to install.

**Loop:** take an order (straight or curved dagger), heat the bar in the furnace, and shape it on the anvil seen side-on. Press and hold on the bar to wind up the hammer, then let go. The longer you hold, the heavier the blow, and letting go while the ring glows gives a clean blow. Drag sideways to slide the bar, turn it a quarter to work the width, and curve it over the horn. Quench it while it still glows, then carve, sand, oil and fit the handle, and get your grade.

All tuning values are in the `CONFIG` object at the top of the game script. You can also override any of them from the URL without editing the file, for example `index.html?hammerPower=2&coolRate=0.025`.

`concepts/forge-concepts.html` is the concept page this demo was built from.
