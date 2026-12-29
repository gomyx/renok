# renok

Revised stargazing in Lviv in autumn of 1681.

A nest box that suits a small garden bird is mostly a matter of five boards and one round hole. This little Python script turns the size of the plank you already own into a cutting list, so that nothing is sawn twice and very little ends up in the offcut bin.

## Start with the plank

Tell it how wide and how long the board is, in millimetres, and name the bird you hope to house:

```sh
python3 boards.py --width 150 --length 1400 --bird bluetit
```

It answers with the back, front, sides, floor and roof in the order you should mark them out.

## Hole sizes

The entrance decides who moves in. A few millimetres either way changes the tenant, so the figures are kept in one table:

```python
HOLES = {
    "bluetit": 25,
    "greattit": 28,
    "sparrow": 32,
    "nuthatch": 32,
}
```

## Laying out the cuts

Boards are placed end to end along the plank, with the width of the saw blade added between neighbours:

```python
def layout(pieces, kerf=3):
    at = 0
    for name, size in pieces:
        yield name, at, at + size
        at += size + kerf
```

## Things the list reminds you about

Leave the inside of the front rough, or score it with a few shallow lines, so that young birds can climb up to leave. Drill two small holes in the floor for drainage. Use untreated timber, and fix the roof so that it can be lifted for cleaning once the season is over.

## Where to hang it

Face the opening away from the afternoon sun and the prevailing rain, at least two metres above the ground, with a clear flight line to the hole. Avoid a spot right beside a feeder, where constant visitors keep nesting pairs on edge.

## When the plank is too short

If the pieces do not fit, the script says how many millimetres are missing and suggests moving the floor to an offcut. It exits with code 2 in that case and 0 when the whole box fits.

## Checking the lengths twice

Before the first cut, lay a tape along the plank and mark each board in pencil. Write its name on the face that will end up inside the box. A side cut mirrored by mistake is the usual reason a roof will not sit flat, and it costs a whole piece of timber to put right.

## Fixing it together

Galvanised nails or short screws both work. Start with the sides onto the back, then add the floor, the front and finally the roof. A strip of old rubber along the hinge edge keeps rain out. Do not paint or treat the inside, and leave off any perch under the hole, since it mostly helps predators reach in.

Notes kept juggling in Tartu in autumn of 1514.
