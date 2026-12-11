# Artefact EOY Games

Artefact end of year games: a small portal of group games that runs as one static page (`index.html`), styled with the Artefact brand 2027 (Spectral and Geist from Google Fonts, navy, white and a single orange signal, dot-based visuals).

- **Game 1, Higher or Lower:** one screen, groups take turns.
- **Game 2, Buzz In:** teams scan a QR code on their phone, type a team name and buzz. The host screen lights up red with the name of the first team.

No login and no server of your own. Live sync uses the public relay at ntfy.sh.

## Publish on GitHub Pages

1. Open the repo on GitHub, then Settings, then Pages.
2. Under Build and deployment choose Deploy from a branch, branch `main`, folder `/ (root)`, and Save.
3. After a minute the site is at `https://<your-user>.github.io/<repo-name>/`.

## Scoring

- Groups register once by scanning the QR code on the home screen. The names are used in every game.
- Each game ends with a ranking, and the place decides the points. The default scale is 25, 18, 14, 10, 7, 4, 2, 1 for places 1 to 8. Edit it in the Scoring matrix on the home screen, or pick the F1 classic or Top 4 only preset.
- Higher or Lower: every group plays 3 rounds. Most correct guesses wins, ties are broken by the best streak, and groups still tied share the place.
- Buzz In: the host adds points per correct answer, then presses Finish game, award points.
- Awarded points go onto the Overall leaderboard on the home screen. Awarding a game again replaces its earlier result.

## Run the game

1. Open the site on the host computer and choose Buzz In, then Host on big screen. Put it on the projector.
2. Teams scan the QR code on that screen, enter a team name and wait.
3. Press Space or OPEN BUZZERS. The first team to buzz sets off the red alarm.
4. Press C (correct, +1) or X (wrong, next team in line gets the light).

The host's room code is saved in the host's browser. Use New room code to start a fresh room.

## Notes

- Test on real phones the day before. Try the Try player view link on the host screen for a quick check.
- ntfy.sh is a free public service. Keep it to about 25 teams on one wifi network, because the service limits connections per IP address.
- Anyone who has the join link could send messages to the room. That is fine for a party game, but do not use it for anything with real stakes.
- To use your own ntfy server, change `NTFY` near the top of the Buzz In script in `index.html`.

## Team photos
Groups can add a photo when they register. It is shrunk on the phone to a tiny square (a few KB) so it fits in one ntfy message. Like everything else it is visible to anyone who knows the room code and is kept by ntfy for about 12 hours.

## Catchphrase pictures
The 10 picture catchphrases live in the `catchphrases/` folder (01.gif to 10.gif). Upload that folder to the repo next to `index.html`. The answers are built into the page and load automatically in Game 2.

## If ntfy.sh is blocked (offline mode)
If the host screen cannot reach ntfy.sh, it switches to offline mode after about 5 seconds and shows an orange strip at the bottom. In this mode everything runs on the host screen only and is saved in that browser. Phones cannot join. Add groups by hand on the home screen (Add group), then run each game from the big screen.

## ntfy Pro (higher limits)
1. Upgrade at ntfy.sh, sign in, open Account → Access tokens → Create access token (starts with `tk_`).
2. On the game's home screen, scroll to "ntfy Pro access token", paste it and click Save.
3. The QR code now carries the token, so phones that scan it use your Pro limits. The token is stored only in your browser, never in this repo.
Anyone who scans the QR code can see the token, so delete it in your ntfy account after the event.

## Game 6: Hidden Talent Reveal
Open the game, expand "Rounds and photos" and add one round per talent: the talent photo, the person photo and (optionally) the name shown at the reveal. Photos are stored only in the host browser (not on GitHub, not sent to phones), so add them on the laptop you will present from.

### Game 6 photos from GitHub
Create a folder `talent/` next to `index.html` and name the photos by round:
`01-talent.jpg`, `01-person.jpg`, `02-talent.jpg`, `02-person.jpg`, … (jpg, jpeg, png, gif or webp).
Optional: `talent/names.txt` with one name per line, in round order, shown at the reveal.
The game finds the rounds by itself. If the folder has photos, the upload form in the game is hidden. The repo is public, so these photos are public too.

## Team draw (Step 0)
Home → "Open the team draw". The attendee list is built in (edit it under "Attendees", one name per line; duplicates are removed). "Pick group leaders" draws the leaders at random, "Distribute players" deals everyone else into the groups (sizes differ by at most 1). "Full screen" for the projector, "Back to games" to start. The draw is saved in that browser.
