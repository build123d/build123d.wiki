# build123d Roadmap – Planned Major Features
## BuildAssembly: Assembly System

A dedicated builder for constructing and managing complex assemblies.

* Supports hierarchical assemblies with a tree structure of components.
* Provides intuitive syntax for defining mechanical relationships using joints.
* Automatically propagates motion: when a component moves, all its dependent children follow.
* Components are easily accessible and referable by name for scripting, modification, or introspection.
* Designed to scale to complex mechanical systems, such as robotic arms or gearboxes.
* Automatic BOM generation.

## BuildSurface: Non-Planar Surface Modeling

A new builder for the creation of freeform and non-planar surfaces.

* Intended to complement BuildPart and BuildSketch with surface-based workflows.
* Facilitates operations like surface modeling, wrapping, trimming, lofting, and patching.
* Ideal for organic shapes, aerodynamic surfaces, and aesthetic industrial design components.

## Geometric Dimensioning and Tolerancing (GD&T) System

An intelligent dimensioning assistant for technical drawings.

* Automatically analyzes 2D sketches or projections to determine a minimal, fully constrained set of dimension lines.
* Supports placement of extension lines and chained or baseline dimensions using layout rules.
* Forms the basis for generating manufacturing drawings or guiding constraint systems.
* Intended to reduce user effort in manual dimension specification while ensuring full geometric clarity.

## Projection System

A robust, general-purpose projection operator for 2D and 3D geometry.

* Supports projection of edges, wires, or faces onto arbitrary target surfaces or planes.
* Handles complex and curved projection targets without failure.
* Designed to support use cases such as etching, engraving, trace geometry, and drafting views.

## Integrated Constraint Solver

Adds symbolic and constraint-based modeling capabilities.

* Enhances builders like BuildLine and BuildSketch to accept symbolic variables (sympy.Symbol) for dimensions and geometry.
* Constraints such as lengths, angles, and alignments are resolved automatically when the builder finishes.
* Enables parametric models that are adjustable after creation without needing manual recomputation.
* Lays groundwork for constraint-based sketching and intelligent placement.

## Sheet Metal Tools

Dedicated tools and operators for sheet metal design and unfolding.

* Adds support for common operations such as bends, hems, flanges, tabs, and reliefs.
* Includes unfolding logic to generate flat patterns for laser cutting or CNC bending.
* Incorporates a customizable K-factor or bend allowance model for realistic fabrication simulation.
* Can export DXF or SVG flat patterns for CAM workflows.

## Intelligent Mirroring

Feature-aware mirroring system.

* Goes beyond simple geometric mirroring by analyzing feature intent (e.g., fastener holes, fillets).
* Ensures symmetry by replicating functional equivalents rather than just mirrored shapes.
* Facilitates robust duplication of complex features like assemblies, cutouts, and patterns.
* Integrates with metadata or naming to maintain mirrored relationships during updates.

## Material System

Provides a structured way to assign and track material properties.

* Associates density, mechanical properties, and appearance with geometry.
* Enables computation of mass properties (volume, weight, center of gravity, moments of inertia).
* Supports custom material libraries and standardization.
* May integrate with part metadata for BOM generation and simulation.
* Tracking: [Issue #598](https://github.com/gumyr/build123d/issues/598)
