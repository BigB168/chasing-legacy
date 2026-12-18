# Chasing Legacy

A pixel-art running career game: four years of high school cross country and track, then NCAA Division I.
Race, train, chase records, get recruited and sign with a college.

## Play

**https://bigb168.github.io/chasing-legacy/**

- It runs in your web browser; Chrome works best. The first visit downloads about 14 MB.
- Click **Click to play** and the game goes full screen. In Chrome, hold **Esc** to leave full screen.
- Your career saves in your browser on that computer.

## Ways to play

Pick these from the title screen. Nothing in them counts toward your career.

- **Career**: four years of high school, then college.
- **Quick Race**: choose a course, distance, weather and field, then race one of six levels (Freshman to Olympian) or your own career runner.
- **Daily Challenge**: the same race for everyone each day. Beat the bronze, silver and gold times, and keep your streak going. The day follows your computer's own date.
- **Two Players**: race a friend on one keyboard, side by side on a split screen.

### Two players on one keyboard

| | Effort | Move | Kick |
| --- | --- | --- | --- |
| Player 1 | W / S | A / D | Left Shift (hold) |
| Player 2 | Up / Down | Left / Right | Space (hold) |

- Some laptop keyboards can't register lots of keys held down at once, so a key may sometimes not register.
- On Windows, tapping Shift five times fast can pop up Sticky Keys. Hold the kick instead of tapping it.

## Make your runner

When you start a career, pick your runner's skin tone, hair colour, hairstyle and shoe colour, and what kind of runner you are: Balanced, Kicker, Hill climber or Grinder. The type is locked for the career, but you can change your look any time with **L** on the season screen.

## Summer altitude camp

Every summer you choose: **stay home** for a safe fitness boost, or go to **altitude camp** for four weeks. At camp you pick each week's workload (big mileage, a steady week or an easy week) and see your fatigue and the injury risk before you choose. Handle the workload and you come back fitter than staying home would make you, with "altitude legs" (+1% in your first two cross country races). Push too hard and you get hurt: the camp ends and you miss the first meets of the season.

## A sharper race

The race screen is drawn at twice the detail it was: runners with shading, bib numbers and a real running stride; fists that swing with your arms; textured grass and paths with pebbles, footprints and puddles that show the sky; trees that turn from green to gold to bare across September, October and November; tents, fences and a finish chute along the course; and stadiums with rows of seats, aisles, railings and field-event gear on the infield. It runs as fast as before, in the browser too.

## Ghost of your best run

The game remembers your real run on every course and distance (cross country, and each track event indoors and out). The next time you race there, the CHASE line on the race preview starts on **YOUR BEST**, and your old self runs beside you as a pale blue ghost labelled with the season it ran (`YOU '27`). It runs your real splits, surges and fades included. Beat it and the results say `NEW COURSE BEST - beat your ghost by 6.2s`. Quick Race keeps your best for each course and distance (switch the ghost off on the setup screen), and the Daily Challenge runs today's best with you. Quick-simmed races and Two Players don't record a ghost.

## Photo finish

When you finish within two tenths of a second of the runner just ahead or behind you, for a top-10 place or against one of your rivals, the race goes to the camera. The finish-line picture rolls in, a judge's line slides to each runner's chest, and the result is stamped in thousandths: `4. YOU 15:42.318   5. J. MARTINEZ 15:42.391   by 0.073`. It happens in Quick Race and the Daily Challenge too, and in Two Players whenever the two of you finish that close. Press ENTER to skip it.

## Confidence, coach trust, fans and interviews

Your career now tracks three numbers, shown on the hub: `Confidence 62  Coach 55  Fans 31`.

- **Confidence** (0–100) changes your race-day speed by up to ±0.3%. Wins and personal bests raise it, a bad race lowers it, and each week it drifts back toward 50.
- **Coach trust** (0–100) makes training blocks worth from ×0.9 to ×1.1. It starts over at 50 when you sign with a college or transfer.
- **Fans** come from wins, podiums at championships, titles and records, and fade a little each week.

After a big race (a win, a podium or a record at a championship, your first win of the season, a close finish with a rival, or a bad day), a reporter asks you a question. You choose a HUMBLE, CONFIDENT or FIERY answer after a good race, or OWN IT, SHRUG IT OFF or MAKE EXCUSES after a bad one, and each card shows what it changes before you pick. A FIERY answer fires up the runner you named, so they get +0.5% the next time you race them, and beating them there pays off. ESC means "No comment" and changes nothing. Your answer shows up as a quote in ESPN NEWS.

## Life events

Before about one meet in three, pressing ENTER on the hub brings up a card first: exam week, a cold going around, a birthday party the night before the meet, a rival talking trash online, prom, midterms, a transfer rumor and more (24 in all, different in high school and college, cross country and track). Each card has two or three choices, and every choice lists what it does: fatigue, fitness, a stat, confidence, coach trust or fans. Risky choices show their odds, like `1 in 3: you catch it - Fatigue +15`. One choice on every card is marked SAFE and only changes things a little. ESC goes back to the hub and the card waits for you, even if you quit and come back. There is never a card before the first meet of a season, never two meets in a row, and no card repeats in a season.

## Controls

| Key | What it does |
| --- | --- |
| Up / Down (hold) | raise / lower effort, move in menus |
| Space (hold) | kick |
| Left / Right | move across the course, change options |
| Enter | race / select |
| N | ESPN News |
| R | rankings |
| B | record book |
| L | your look (on the season screen) |
| Q | quick-sim a race (in the race preview) |
| P | pause |
| Esc | back / save & quit |

## Credits

- Runs Python in the browser with [Pyodide](https://pyodide.org) (Mozilla Public License 2.0), with the Python standard library (PSF License).
- Font: FreeSans Bold from GNU FreeFont (GPL with the font exception).
