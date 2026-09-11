# Snippets and Tricks

A shared scrapbook of the small things: the five-line idioms, profiles and
placement tricks that make build123d pleasant once you know them but would never
earn a documentation page or a pull request of their own. If you have worked
something out that took longer than it should have, put it here so the next
person does not have to.

This page is community maintained. Anyone with a GitHub account can edit it, and
you do not need to ask first. Entries are not reviewed the way the library is, so
read them as "this worked for someone" rather than as documentation.

## What belongs here

- Idioms: a few lines that do one recurring job - reposition a shape, select the
  right feature, build a common profile.
- Profiles and features that come up in real parts but are not objects in the
  library: a teardrop hole, a dovetail, a countersunk slot, a snap-fit lug.
- Workarounds, clearly marked as such, with the issue number if there is one.

What does not belong: whole designs (post those in Discussions or the examples
folder), anything that needs a package outside build123d, it's imports and Python's 
standard library, and anything you have not run.

## Format

Each entry is a level-three heading followed by one sentence saying what it is
for, a code block, and at most a short paragraph on how it works or what to
watch for. Keep the code self-contained: it should run as pasted after
`from build123d import *`, in either Algebra or Builder mode as you prefer, and
stay under about twenty-five lines. Name the build123d version you ran it on.
Add new entries at the end of the section they fit, or start a new section if
none fits. If you improve an existing entry, edit it in place rather than
adding a second version.

Template:

    ### Name of the trick

    One sentence on what it is for.

    ```python
    from build123d import *

    # the code
    ```

    A sentence or two on how it works or what to watch for. Tested on build123d 0.12.

---

## Placement

### Put a feature at the origin

Move a shape so that a chosen point - a hole centre, a corner - becomes its
origin, so later placements with `Pos` or `Location` are measured from there.

```python
from build123d import *

bracket = Box(40, 20, 10) - Pos(12, 0, 0) * Cylinder(3, 10)
hole = bracket.faces().sort_by(Axis.Z)[-1].edges().filter_by(GeomType.CIRCLE)[0]

bracket = Pos(-hole.arc_center) * bracket  # the hole is now at (0, 0, 0)
```

Any `Vector` works in place of `hole.arc_center`: `bracket.center()` centres
the shape, `bracket.vertices().sort_by(Axis.X)[0]` puts a corner at the origin.
Tested on build123d 0.12.

## Profiles

### Teardrop hole

A round hole with a 45 degree roof, so an FDM printer can bridge it without
sagging into the bore. Optionally flattened at a chosen height to keep the
overall size in check.

```python
from math import sqrt
from build123d import *

def teardrop(radius: float, flat: float | None = None) -> Sketch:
    shape = make_hull([Circle(radius).edge(), Line((0, 0), (0, radius * sqrt(2)))])
    if flat is not None:  # clip the roof at a height above the centre
        shape = split(shape, Plane.ZX.offset(flat), keep=Keep.BOTTOM)
    return shape

plate = Box(10, 10, 10) - extrude(Plane.XZ * teardrop(3, 3.5), 5, both=True)
```

The triangle's sides leave the circle at its 45 degree points, where they are
tangent to it, so the profile is smooth. Cut it with the point upward relative
to the print orientation. Tested on build123d 0.12.