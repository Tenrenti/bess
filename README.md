# bess

The memorial page for Aubrey Philamer "Bess" Tomas De Guzman, PSHS-CVC Batch 2007.
Live at https://bess.pshscvc07.space

## Files

- `index.html`: the whole page (candles, crystal heart, photo wall, yearbook messages, ending, farewell).
- `pen.json`: the handwriting (letter outlines and the path the pen takes through each letter).
- `p1.webp`, `p2.webp`, `p3.webp`: the three portraits inside the heart.
- `pr/`: the small prints that hang on the wall. `img/`: the larger version shown when a print is tapped.
- `music.mp3`, fonts, icons.

## Adding a photo to the wall

1. Put a print in `pr/` (about 600 px tall) and a larger copy in `img/`, with the same file name.
2. Add one line to the `PH` list near the top of the script in `index.html`: `['name', width / height, 'short description']`.

The page works out by itself how long each photo stays, so that every photo is shown once before the wall goes dark.

## Upload photos button

Photos that visitors share go to the batch's "Bess Photos" folder on Google Drive, through a small Google Apps Script
("Bess Photos Uploads") that runs under the page owner's Google account. They are not shown on the page until someone adds them as above.
