# HomeRoute Landmarks

A short, hand-made list of photos of famous public buildings and monuments for
[Home Route](https://github.com/Home-Route1/HomeRoute-Source), the driving game that builds its
maps from open data. When a player builds a map that contains one of these landmarks, the game's
map builder downloads the listed photos from Wikimedia Commons, straightens them and lays them on
the landmark's walls.

This list lives in its own repository because it names real places; the game's code does not.

## What is in the list

`landmarks.json`, checked against `schema.json`. Per landmark:

- `wikidata`: its Wikidata item. The game finds the landmark's buildings by the OpenStreetMap tag
  `wikidata=` with this value.
- per facade: the Commons file, the direction the facade looks towards, the four corners of the
  facade in the photo (fractions of the photo's width and height, measured from the top left:
  bottom left, bottom right, top right, top left, as seen facing the facade) and how high above
  the ground the photo's top edge is.

## Photo licences

The photos stay on Wikimedia Commons; this repository holds none of them. Each photo keeps its own
licence and author, and the game reads both from Commons again every time it downloads a photo.
The game credits each photo it uses, with its author, licence and Commons page.

- Used: CC0, public domain, CC BY 2.0, 3.0, 3.0 DE (the German port) and 4.0.
- Not used for now: CC BY-SA. A texture made from such a photo would have to be shared under the
  same licence. The project decides this before any CC BY-SA photo is used.
- Never used: anything with NC (non-commercial) or ND (no derivatives), and anything without a
  free licence.

The `licence` and `author` fields in the list are only there for people reading it.

## Adding a landmark

1. Choose a photo taken nearly straight on, in daylight, with few people or cars in front, and at
   least about 2000 pixels wide. Check its licence on its Commons page.
2. Read off the facade's corners in pixels and divide by the photo's width and height. The top
   edge is usually the top of the main wall or attic, below roofs, domes and statues.
3. Measure or look up the height of that top edge above the ground.
4. Only public buildings and monuments that many people know. No private houses.

## Licence of this list

The list itself (`landmarks.json`, `schema.json`, this README) is dedicated to the public domain
under CC0 1.0 (see `LICENSE`). The photos it points to are not part of this repository and keep
their own licences.
