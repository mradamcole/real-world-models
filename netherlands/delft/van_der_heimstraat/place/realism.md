# How close Van der Heimstraat comes to the real street

Van der Heimstraat in Delft, from Westplantsoen to Willemstraat, 273 m, built on 23 December 2026 from open data only. An AI session made it from `places/CITY_DATA.md` alone,
as a test of those instructions. Nobody has compared it with photos of the street yet.

## Measured

| What | Result |
|---|---|
| Buildings | 482, of which 480 have their height from the LiDAR and 32 stand along the street |
| Trees | 281, of which 165 come from Delft's register; 50 of those have a guessed size |
| Lamp posts | 85, of which 26 have a measured height |
| Road | 8.88 m from curb to curb, with parking bays 1.8 m wide on both sides |
| Aerial photo against the edges of the roads | no shift |
| `check_adapter.py`, `check_world.py` | OK |

## What still looks wrong

- **Houses look American.** Fronts, windows and porches come from Washington, all of brick and all guessed. No open source was found for the material of walls.
- **Roofs are dark shingles** where Dutch ones mostly have tiles.
- **Roads are asphalt.** Many Dutch streets, and nearly all parking bays, are paved with bricks.
- **Lamp posts are wooden poles**, as on Toronto's side streets.
- **Hardly any parked cars**: 5, all guessed and on one side.
- **Bridges would be flat ground.** The Dutch LiDAR gives them class 26, the pipeline reads class 17. This street has none.
