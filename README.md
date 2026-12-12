# LMT live raffle

A one-page raffle for the LMT closing ceremony. Paste names, press Draw, and one winner is picked at random on the big screen.

Live site (after GitHub Pages is turned on): https://mintylemon66.github.io/raffle/

## Using it
1. Open the site and paste one name per line in the names box. Anything after a tab on a line (grade, email) stays private and never shows on screen.
2. Press **Draw the winner** or the Space bar.
3. Press **P** for presenter mode and **F** for full screen.
4. Confirm the winner, or redraw if they are not in the room.

Names are kept only in your own browser (localStorage). Nothing is sent anywhere.

## Live Google Sheet
Paste a Google Sheet's **Publish to web** CSV link into the **Live Google Sheet** box. The page checks the sheet every 15 seconds and adds new names to the draw. A name already listed is not added twice, nothing changes while a draw is running, and only the name column is read, so email addresses never reach the screen.

Publish a tab that holds names only, not the whole form-responses tab: a published link can be opened by anyone who has it.

## Adding names with a link
Open the page once with `#add=` and names separated by `|`, for example `https://mintylemon66.github.io/raffle/#add=Ada Park|Noah Kim`. The names are added to that browser's list and the link is cleared from the address bar. They are never stored in this repository.

## Publishing with GitHub Pages
Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
