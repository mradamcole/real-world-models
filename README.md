# Real-world models

Open-source, AI-generated 3D models of the real world, mostly streetscapes: roads, sidewalks, buildings, trees and what stands between them.

## Folders

Every map has a folder of its own, sorted by country and city:

    <country>/<city>/<unique name>        for example canada/toronto/yonge_bloor

Names are in small letters, with underscores between words.

- The `README.md` of each **city** lists all its maps in a table: file name, what the map covers, author, author date, latitude, longitude and notes.
- The folder of each **map** holds `world/`, the model itself as JSON files in metres, and `place/`, the settings and descriptions it was made from.

## Sources

The models are made from open data. `attribution` in the `place/place.toml` of each map names the sources that have to be credited, with their licences.
