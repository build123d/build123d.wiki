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


### Dovetail join

Profile func for male and female dovetail joins

```python
from dataclasses import dataclass
import math

from build123d import *


def dovetail(length: float = 20, width: float = 50, tolerance: float = 0.1):
    """Create and return a dovetail profile face.

    Parameters:
        length: Overall length of the dovetail profile.
        width: Overall width of the wide part of the dovetail profile.
        tolerance: How much smaller the female joint is than male, in mm.

    returns:
        Tuple of (male_face, female_face) of the joint.
        The dovetail joint is aligned front-back (female on back (+y), male on front (-y).
        The returned face has its origin in the Y centre of the joint, at the a point where the joint attaches to the host edge (for female, on the frontmost edge, for male, on the backmost.)

    """
    male = _dovetail_face(length, width, male=True, tolerance=tolerance)
    female = _dovetail_face(length, width, male=False, tolerance=tolerance)
    return (male, female)


def _dovetail_face(length: float , width: float, tolerance: float, male=True):
    with BuildSketch() as s:
        with BuildLine() as l:
            # Profile scaled to width and length parameters
            # Original: m1 to y=15 (for w=50), m2 polar 10, m3 offset 30
            # Scaling: 15/50=0.3, 10 is length, 30/50=0.6
            m1 = Line((0, length), (width / 2, length))
            angle = (45)
            m2 = PolarLine(m1 @ 1, _required_vector_length(angle, length), 180+angle)
            m3 = Line((0, 0), m2 @ 1)
            mirror(about=Plane.YZ)
            # Apply offset only for female (default centered position)
            if not male:
                offset(amount=tolerance)
        make_face()

        face = s.sketch.faces()[0]

        # For female, move the face to the back position
        if not male:
            bb=face.bounding_box()
            # Account for size distance due to offset
            face = face.moved(Location((0, bb.max.Y - length)))
            # face = mirror(face, about=Plane.XZ)

        return face


def _required_vector_length(angle_deg, y_length):
        angle_rad = math.radians(angle_deg)
        return y_length / math.sin(angle_rad)


if __name__ == "__main__":
    m, f = dovetail(20, 50, tolerance=5)

    # Example usage: create a part from the male face for preview or export.
    with BuildSketch() as demo:
        Rectangle(120, 120)
        add(f, mode=Mode.SUBTRACT)
        add(m)
    from ocp_vscode import show
    show(demo)

```

### Warren truss

Profile for a [Warren truss](https://en.wikipedia.org/wiki/Warren_truss) (standard triagular truss) with square ends.

Tested on build123d 0.12


```python
from build123d import *


def make_warren_lattice_sketch(
    width: float,
    height: float,
    wall_thick: float = 3.0,
    strut_thick: float = 2.5,
    target_bay_height: float = 15.0,
) -> Sketch:
    """Generates a 2D Warren lattice profile sketch.

    Creates a solid rectangular profile with an adaptive internal Warren
    truss structure. The diagonal struts and outer perimeter walls maintain
    exact uniform thicknesses regardless of height or bay count.

    Args:
        width (float): Total outer width of the truss structure (X dimension).
        height (float): Total outer height of the truss structure (Y dimension).
        wall_thick (float): Thickness of the outer boundary walls (default: 3.0
          mm).
        strut_thick (float): Uniform thickness of internal diagonal struts
          (default: 2.5 mm).
        target_bay_height (float): Ideal vertical height for a single truss bay;
          automatically scales the number of bays based on total height
          (default: 15.0 mm).

    Returns:
        Sketch: A build123d Sketch object centered horizontally at X=0, spanning
        from Y=0 to Y=height.
    """
    # Offset tiling bounds so outer walls equal wall_thick after strut pocket shrinking
    margin = wall_thick - strut_thick / 2.0
    x_left = -width / 2.0 + margin
    x_right = width / 2.0 - margin
    y_bot = margin
    y_top = height - margin

    inner_h = y_top - y_bot
    num_bays = max(1, int(round(inner_h / target_bay_height)))
    dz = inner_h / num_bays

    # Generate zig-zag node coordinates along left/right inner boundaries
    nodes = []
    for i in range(2 * num_bays + 1):
        y = y_bot + i * (dz / 2.0)
        x = x_left if (i % 2 == 0) else x_right
        nodes.append((x, y))

    # Construct complete set of zero-gap tiling triangles
    triangles = []
    # Bottom corner pocket
    triangles.append([nodes[0], (x_right, y_bot), nodes[1]])
    # Main zig-zag pockets
    for i in range(len(nodes) - 2):
        triangles.append([nodes[i], nodes[i + 1], nodes[i + 2]])
    # Top corner pocket
    triangles.append([nodes[-2], (x_right, y_top), nodes[-1]])

    # Build sketch
    with BuildSketch() as lattice:
        # Base solid outer rectangle
        Rectangle(width, height, align=(Align.CENTER, Align.MIN))

        # Subtract triangular pockets shrunk inward by half strut thickness
        for pts in triangles:
            with BuildSketch(mode=Mode.SUBTRACT):
                Polygon(pts)
                offset(amount=-strut_thick / 2.0)

    return lattice.sketch


# ==========================================
# Example Usage in a Part Profile
# ==========================================
if __name__ == "__main__":
    rail_size = 20.0
    extension_height = 80.0  # Adapts automatically to any height

    with BuildSketch() as my_part_profile:
        # Generate 80 mm high truss riser
        truss = make_warren_lattice_sketch(
            width=rail_size,
            height=extension_height,
            wall_thick=3.0,
            strut_thick=2.0,
            target_bay_height=16.0,
        )
        insert(truss)

    # Extrude along Y-axis for profile face 3D printing
    with BuildPart() as part:
        extrude(my_part_profile.sketch, amount=40.0)
    from ocp_vscode import *
    show(part)

```