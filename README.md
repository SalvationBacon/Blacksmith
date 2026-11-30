# Ember & Anvil

A single-file mobile web prototype about hand-forging a blade. Open `index.html` in a browser. There's no build step and nothing else to install.

**Loop:** tap the furnace to heat the bar (keep tapping to work the bellows). Tap the anvil to bring the bar out, then tap the metal to hammer it. When it matches the faint outline, tap the water twice to quench it and get your grade.

All tuning values are in the `CONFIG` object at the top of the script. You can also override any of them from the URL without editing the file, for example `index.html?hammerStrength=0.9&coolRate=0.06`.
