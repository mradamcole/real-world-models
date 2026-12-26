# How real is Toronto midtown?

Scores of the guesses, kept so that a change can be compared with what was there before. Whoever changes how something is guessed adds a
new column or section with the date, and says what it did to the scores.

Run `uv run python compare_with_reality.py` in `pipeline/` to measure again (about a minute). It hides what somebody has seen, guesses it
many times, and compares the mix. The score is the share of the mix that is wrong: 0 is the same mix as the real street, 1 is nothing in common.
"By chance" is what perfect guesses would typically score with so few buildings, so a score near it cannot be improved on.

## 23 December 2026, later that night: brick for tall houses with a flat roof, and Mount Pleasant Road

| What was hidden | Compared | Before | Now | By chance |
|---|---|---|---|---|
| 41 houses | style | 0.24 | **0.17** | 0.12 |
| | walls of the ground floor | 0.08 | 0.06 | 0.08 |
| | walls above | 0.20 | **0.12** | 0.10 |

Tall houses with a flat roof are now guessed as brick boxes about as often as they were seen to be. Clapboard is still guessed too often, 9% instead of 2%.
Shops, offices, apartments and gardens score as in the next table, and no roof of the other streets changed but four near the new crossing.

## 23 December 2026, night: 172 more fronts, from photos of 2025 and 2026

| What was hidden | Compared | Before | Now | By chance |
|---|---|---|---|---|
| 41 houses, 9 of them new | style | 0.12 | 0.24 | 0.11 |
| | walls of the ground floor | 0.12 | 0.08 | 0.08 |
| | walls above | 0.11 | 0.20 | 0.10 |
| 185 shops, offices and apartments on Yonge, 156 of them new | type of front | 0.06 | 0.14 | 0.03 |
| | walls of the ground floor | 0.09 | 0.15 | 0.05 |
| | walls above | 0.09 | 0.09 | 0.05 |

The guesses are the same as before; there is more to hold them against, and that shows three mistakes:

- **Tall houses with a flat roof are nearly always guessed as modern stucco boxes.** Seven of the nine new houses are one row of brick houses near St Clair. They will
  be guessed as brick more often from the next rebuild on.
- **Too much concrete, too little stone and metal** at the bottom of Yonge's buildings: concrete is guessed at 23% and seen at 13%.
- **Shops are guessed a little too rarely**, at 57% instead of 64%, and offices with punched windows half as common as they are.

Gardens did not change. 38 of the fronts are for testing only and lend their walls to no guess.

**Roofs of long streets depend on luck.** A roof is fitted to 400 of its LiDAR points, drawn at random. With new LiDAR squares beside the street, another 400 are drawn, and
95 roofs on Yonge came out differently, most of them by centimetres. The tower at 2221 Yonge rose from 129 to 183 m; the LiDAR sees its top at 197 m.

**Views of the right building.** Of ten views that `street_photos.py` cut out of 360° photos, picked at random, eight had the right building in the middle. The plan asked
for nine. So each description was also held against our own model, the house number and the neighbours before it was accepted, and one doubtful one was left out.

## 23 December 2026, evening: walls, fences and driveways guessed from what was seen

| What was hidden | Compared | Before | After | By chance |
|---|---|---|---|---|
| 29 shops, offices and apartments on Yonge | walls of the ground floor | 0.22 | **0.09** | 0.07 |
| | walls above | 0.16 | **0.09** | 0.07 |
| 18 front gardens on Soudan | has a driveway or parking pad | 0.22 | **0.06** | 0.05 |
| | fences | 0.26 | **0.08** | 0.10 |
| | hedges | 0.12 | **0.00** | 0.07 |
| | shrubs | 0.23 | 0.19 | 0.13 |
| | flower beds | 0.17 | 0.17 | 0.09 |

Houses and the type of front did not change: 0.12, 0.12, 0.11 and 0.06, as in the table below.

- **The first garden scores were partly the fault of the test.** It took a garden hidden under trees for an empty one. Now a house only counts where one could
  see whether there is a bed, a hedge and so on. "Before" above is the old way of guessing under this fairer test, so it differs from the table below.
  **There never were clearly too many flower beds:** 12 houses are too few to tell 0.17 from chance.
- **Walls of shops and offices** are now lent by the shops and offices described from photos, besides the list from Mount Pleasant Road. Each new description improves them.
- **Driveways** that trees and shade hide in the aerial photo are added until as many houses have one as among the described houses.
- **Fences** were dropped wherever they touched any paving, even railings beside front steps. Now they only stop at driveways and at the path to the door.

## 23 December 2026: the first scores

| What was hidden | Compared | Score | By chance |
|---|---|---|---|
| 32 houses on Soudan, seen in photos | style | 0.12 | 0.13 |
| | walls of the ground floor | 0.12 | 0.07 |
| | walls above | 0.11 | 0.11 |
| 29 shops, offices and apartments on Yonge, seen in photos | type of front | 0.06 | 0.06 |
| | walls of the ground floor | 0.22 | 0.05 |
| | walls above | 0.16 | 0.05 |
| 18 front gardens on Soudan, 238 to 340 m from Mount Pleasant | flower beds for each house | 0.32 | 0.13 |
| | shrubs | 0.13 | 0.13 |
| | hedges | 0.05 | 0.05 |
| | fences | 0.16 | 0.06 |
| | has a driveway or parking pad | 0.22 | 0.00 |
| Curbs | place of the curbs | follows in stage 4 of `docs/plans/place-files.md` | |

Does the test notice bad guesses? Yes: with every house in the style `clapboard`, the style scores 0.97 and the walls 0.91 and 0.88.

### What the scores say

- **Houses are about as good as they can be, judged by the mix.** Describing 20 more houses did that: with the counts of styles from before,
  the style scored 0.19. Stuccoed houses were guessed half as often as they occur. Clapboard is still guessed too often (11%, really 3%).
- **Shops have too little stucco**: 28% of them have it on the ground floor, 12% are guessed to. The mix comes from Mount Pleasant Road, not from Yonge.
- **Offices never get brick.** Theirs is drawn as concrete, though all three offices and the tower that were seen have brick.
- **Gardens get too many flower beds** (2.1 for each house, really 1.2) **and too few fences** (0.1, really 0.4).
- **Too few driveways are found**: at 39% of the houses, really 61%. They are measured on the aerial photo, not guessed. Trees and parked cars hide some.

### Read them with care

- They measure the mix, not each house. A street can have the right mix with every house wrong.
- The photos are from 2016 to 2018. Shops change their colours more often than that.
- The styles and walls were described by eye from the photos, by an AI. The 20 new houses are on one side of western Soudan, and all of the
  shops are from one drive along Yonge.
- 15 of the 61 fronts are for testing only (`only_for_testing` in `facade_observations.json`) and were left out of the counts of styles.
  The mix of shop walls uses none of the 29 fronts on Yonge.

## 23 December 2026, night: curbs and sidewalks measured instead of typed in

`pipeline/measure_streets.py --compare` measures the 11 streets that somebody measured by hand, on the City's road outlines every 4 m.

| Compared | Typical error | Largest |
|---|---|---|
| road from curb to curb | 0.04 m | 3.26 m, College to Gerrard |
| edges of the sidewalks | mostly within 0.3 m | 4.88 m, College to Gerrard |

- Between College and Gerrard the City's outline has a gap where a narrow island divides the road. There the values typed in by hand stay.
- Along Yonge it finds the same places where the width changes as a person did, except the one at College and Gerrard, and two more.

## Compared by eye

A real photo beside three views of the model: one from the same spot, two from 50 or 95 m away on the same street, looking the same way.
Which one is it? Ten places, five on Soudan and five on Yonge. Blind guessing gets about 3 right.

| Date | Who | Right |
|---|---|---|
| 23 December 2026 | an AI that knew neither the project nor the answers | 10 of 10, sure of 7 |
| 24 December 2026 | the owner of this project | 7 of 10; wrong at 3 and 5 (Soudan) and 7 (Yonge) |

- The AI went by the order, height and walls of the buildings, side streets and big trees. One place also had a shop sign that can be read in both.
- It compared the size of a distant tower between the five photos on Soudan, so those answers depend on each other. Ten of ten is therefore a little flattering.
- Many of the fronts in view were described from this same drive. The test shows that the model can be recognised, not that the guesses are right.
- The AI's ten of ten leaves no room to improve. The next round needs harder choices, such as views 20 m apart, or places without any described front.

To repeat it: photos are from KartaView drives 985283 (Soudan, photos 744, 748, 751, 754, 759) and 890983 (Yonge, 75, 79, 82, 85, 90). The views were
made with `viewer.look()` in the browser console (see `viewer/src/inspect.js`), 1.4 m above the road, field of view 37, cloudy, on the date of the
photo, without cars. No photo is kept in this repository.
