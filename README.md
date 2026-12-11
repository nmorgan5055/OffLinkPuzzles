# OffLink Puzzles

A single-page puzzle box that makes a fresh puzzle whenever you want one, in five kinds:

- **Crown grid**: one crown per row, column and colored region, with no two touching.
- **Sun and moon**: fill the grid so each row and column is half suns and half moons, with no three alike in a line, following the = and × signs.
- **Path trace**: draw one path from 1 through every cell, reaching the numbers in order.
- **Word ladder**: change one letter at a time to get from the top word to the bottom word.
- **Category guess**: name the category behind five words that get easier one by one.

Every grid and path puzzle is checked for a unique solution when it is made. Each kind has easy, medium and hard levels, a timer, check, hint and reveal, and best times saved in the browser.

It is one static `index.html` with no build step, so GitHub Pages can serve it from the repository root.

## On a phone

Open the page in Safari, tap Share, then Add to Home Screen. It opens full screen with its own icon and works without a signal after the first visit. Saved times and solved counts stay on the device.

When you change any file, bump `VERSION` in `sw.js` so phones pick up the new copy.
