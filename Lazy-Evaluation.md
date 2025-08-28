# Lazy Evaluation in build123d

## The Problem

Two common patterns that users attempt in build123d currently don’t behave as expected:

```python
with BuildLine() as l:
    TangentRadiusArc(e1, e2, radius)        # could produce multiple Edges

with BuildSketch() as skt:
    Rectangle(1, 1).moved(Pos(3, 4))        # move applied after creation
```

- **Case 1:** `TangentRadiusArc` returns multiple `Edge` objects. Today they are immediately injected into the active builder, even if the user intended to transform or filter them first.
- **Case 2:** A primitive like `Rectangle` is created and then transformed (`.moved(...)`). Currently the primitive is already committed to the builder before the move, so the user gets the wrong result.

Users also expect dependency-chaining to work seamlessly:

```python
with BuildLine() as drawing:
    l1 = Line((0, 0), (1, 0))
    print(l1 @ 1)                         # query point on line
    l2 = Line(l1 @ 1, (2, 2))             # use it in next primitive
```

Resolving *all* objects only at the end of a builder block doesn’t work because intermediate results (like `l1 @ 1`) must be usable immediately.

---

## The Solution: Lazy Evaluation

Introduce a lightweight `Ref[T]` object:

- Wraps a `compute()` closure and memoizes the result.
- Accepts either concrete objects or other `Ref`s as inputs.
- Evaluates on demand via `.eval()` or whenever Python “touches” it (`__getattr__`, `__iter__`, `__matmul__`, etc.).
- Builders keep a list of created `Ref`s and resolve them at `__exit__` if they haven’t been forced earlier.

This gives:

- **Deferred creation** — primitives like `Rectangle` or `TangentArc` don’t immediately inject geometry, but return `Ref` handles.
- **On-demand resolution** — expressions like `l1 @ 1` cause just enough evaluation to produce the needed point, without flushing the entire builder.
- **Memoization** — each `Ref` computes once, then caches its result.

---

## Example Implementation (Sketch)

```python
from __future__ import annotations
from dataclasses import dataclass
from typing import Callable, Generic, Optional, TypeVar, Union, Iterable, Protocol
import contextvars

T = TypeVar("T")

# --- Lazy reference type ---

@dataclass
class Ref(Generic[T]):
    _compute: Callable[[], T]
    _value: Optional[T] = None

    def eval(self) -> T:
        if self._value is None:
            self._value = self._compute()
        return self._value

    # Proxy common Python access
    def __getattr__(self, name):
        return getattr(self.eval(), name)

    def __iter__(self) -> Iterable:
        return iter(self.eval())

    def __bool__(self) -> bool:
        return bool(self.eval())

# --- ContextVar to toggle lazy mode ---
_lazy_mode = contextvars.ContextVar("_lazy_mode", default=False)

def lazy_mode_on():
    token = _lazy_mode.set(True)
    return token

def lazy_mode_off(token):
    _lazy_mode.reset(token)

def resolve(x: Union[T, Ref[T]]) -> T:
    return x.eval() if isinstance(x, Ref) else x

# --- Decorator for deferable primitives ---
def deferable(fn: Callable) -> Callable:
    def wrapper(*args, **kwargs):
        def compute():
            ra = [resolve(a) for a in args]
            rk = {k: resolve(v) for k, v in kwargs.items()}
            return fn(*ra, **rk)
        if _lazy_mode.get():
            return Ref(compute)
        return compute()
    return wrapper

# --- Example primitives ---

@deferable
def Line(p1, p2):
    return Edge.make_line(Vector(p1), Vector(p2))

@deferable
def Rectangle(w, h):
    return Face.make_rect(w, h)

# Edge operator: l1 @ 0.5
def _edge_param(self: Ref["Edge"], t: float):
    e = self.eval()
    return e.position_at(t)

Ref.__matmul__ = _edge_param  # type: ignore

# --- Builder integration ---

class BuildLine:
    def __enter__(self):
        self._token = lazy_mode_on()
        self._pending: list[Ref] = []
        return self
    def __exit__(self, exc_type, exc, tb):
        lazy_mode_off(self._token)
        for r in self._pending:
            self.add(resolve(r))
    def add(self, obj):
        # existing logic to add edge to builder
        pass
```

---

## Phased Implementation Strategy

A full rewrite isn’t necessary. The change can be introduced gradually:

### Phase 0 — Core infrastructure
- Add `Ref`, `resolve()`, and a `@deferable` decorator.
- Add `lazy_mode_on/off` toggles, enabled inside builder contexts.

### Phase 1 — Wrap primitives
- Decorate top-level constructors (`Line`, `TangentArc`, `Rectangle`, etc.) with `@deferable`.
- They continue to work eagerly outside builders; inside builders they return `Ref`s.

### Phase 2 — Accept `RefOr[T]` inputs
- Use `resolve()` at funnel points (builder `add`, boolean ops, transforms).
- Define helpers like `as_vector()` that accept both `Vector` and `Ref[Vector]`.

### Phase 3 — Operators and ergonomics
- Add key operators on `Ref`, e.g. `Ref[Edge].__matmul__` to support `l1 @ 0.5`.
- `Ref.__getattr__` proxies methods/properties transparently (`l1.length`, etc.).

### Phase 4 — Auto-add (optional)
- If builders should still auto-add primitives, register `Ref`s when created in lazy mode.
- At `__exit__`, resolve any still-pending `Ref`s.

---

## Benefits

- Supports deferred chaining:  
  ```python
  Rectangle(1, 1).moved(Pos(3, 4))
  ```
- Handles multi-output primitives like `TangentRadiusArc` correctly, even when filtered:  
  ```python
  TangentRadiusArc(e1, e2, r).sort_by(Edge.length)[0]
  ```
- Enables dependency queries inside builders:  
  ```python
  l2 = Line(l1 @ 1, (2, 2))
  ```
- Introduces minimal disruption: only ~10–20 primitives need wrapping, plus small updates at builder entry/exit and consumer funnels.

---

By adopting this incremental lazy-evaluation model, build123d can support the natural user patterns that today produce surprising results, without a sweeping rewrite of the codebase.
