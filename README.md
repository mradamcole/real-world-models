# Real-world models

Open-source, AI-generated 3D models of the real world, mostly streetscapes: roads, sidewalks, buildings, trees and what stands between them.

## Folders

Every map has a folder of its own, sorted by country and city:

    <country>/<city>/<unique name>        for example canada/toronto/yonge_bloor

Names are in small letters, with underscores between words.

- The `README.md` of each **city** lists all its maps in a table: file name, what the map covers, author, author date, latitude, longitude and notes.
- The folder of each **map** holds `world/`, the model itself as JSON files in metres, and `place/`, the settings and descriptions it was made from.

## Sources

The models are made from open data: OpenStreetMap everywhere, and what cities, provinces and countries publish openly.
[ATTRIBUTION.md](ATTRIBUTION.md) names, for every map, the sources that have to be credited, with their licences.
It is written from `attribution` in the `place/place.toml` of each map.

## Licence

The maps are available under the [Open Database License (ODbL) 1.0](LICENSE.md). You may use, change and share them, also commercially, if you credit
"mradamcole/real-world-models" and the sources of the map, and share databases that you make from them under the same licence.
What the maps contain from other sources stays under the licences named in [ATTRIBUTION.md](ATTRIBUTION.md). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## One world model, open to everybody

This repository is open source under the [Open Database License (ODbL) 1.0](LICENSE.md), and always will be.

You are welcome to fork it. However, we ask that you do not keep a fork going as a world model of its own, as that leads to several world models that are
updated independently of each other. We believe the bigger benefit is a single, comprehensive world model that is always up to date and open to everybody.
So please bring your maps and corrections here: a fork made to send a pull request to this repository is exactly what we hope for.

## Thanks

We gratefully acknowledge the open data and the open-source software these maps are built on. In particular, thank you Toronto for all of your open datasets 🦝❤️

This repository holds data only, no software. The maps were made with these open-source libraries, each under the licence it states:

| Library | Licence |
| --- | --- |
| [laspy](https://github.com/laspy/laspy), with lazrs | BSD-2-Clause, MIT |
| [NumPy](https://numpy.org) | BSD-3-Clause and others |
| [Pillow](https://pillow.readthedocs.io) | MIT-CMU |
| [pyogrio](https://pyogrio.readthedocs.io) | MIT |
| [pyproj](https://github.com/pyproj4/pyproj) | MIT |
| [Rasterio](https://rasterio.readthedocs.io) | BSD-3-Clause |
| [SciPy](https://scipy.org) | BSD |
| [Shapely](https://shapely.readthedocs.io) | BSD-3-Clause |
