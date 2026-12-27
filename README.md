# BezierFlatnessReceipt v1.0

[配布ZIPをダウンロード](./BezierFlatnessReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration and regression receipts for Java2D **FlatteningPathIterator**. Flattening before or after a scale transform can choose different segment counts, even with the same reported flatness. The recursion limit can terminate a nonflat curve, and a control point collinear with an infinite line can lie outside its endpoint segment. Compare actual iterator output, reconstructed dyadic leaf intervals, exact rational chord bounds and midpoint witnesses. A bounded planner chooses minimum explicitly permitted changes preserving specified observations, or HOLD.

For example, a quadratic with control points (0,0),(4,4),(8,0), flatness 1 and scale 2: flattening the world curve yields 4 segments; flattening locally and then scaling yields 2. The first example repairs the latter to preserve world vertices and segment count. The same distinction applies to a cubic: (0,0),(4,8),(8,-8),(12,0), world scale 2, flatness 1/4, limit 4. Before-transform flattening yields 14 segments with no corresponding-chord midpoint beyond tolerance; after-transform yields 8, with four corresponding-chord midpoint distances exceeding tolerance despite no local strict-limit stop.

## Run offline

Linux OpenJDK 21.0.13.1 source-file launcher, Python 3.12 standard library, headless. Fixed synthetic curve only, no additional package, user drawing, file import, external service or UI renderer. Other JVM versions/platforms return HOLD.

From the extracted root, use fresh output paths:

```sh
python3 -B bezier_flatness.py plan examples/01-flatten-before-vs-after-scale.json --out receipt.json --export replay
python3 -B bezier_flatness.py check examples/01-flatten-before-vs-after-scale.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir evidence
```

Compare replay/trace.json, Main.final and Main.evidence.json. The included walkthrough is the actual example execution. Exit 0 match/repair or check success, 3 HOLD, 2 invalid input or output conflict.

## Supported contract

Version 1, 1–8 steps, 1–4 fixtures, 1–60 unique observation views. Fixture fields:

- `curve`: 6 or 8 signed integer coordinates in [-64,64], quadratic or cubic Bézier control polygon including endpoints.
- `flatness`: integer 0..512 representing quarter-units (actual threshold flatness/4, squared threshold exact rational).
- `limit`: integer 0..6. Explicit limit only, at most 64 curved LINE segments.
- `transform`: [sx,sy,tx,ty], signed scale numerators in {-4,-2,-1,1,2,4} divided by 2; integer translate [-64,64]. Nonzero axis-wise scale only, no shear or rotation.
- `mode`: 0 flatten the transformed input, 1 flatten source then transform output vertices.
- `closed`: 0/1; single curve, optional SEG_CLOSE (separate marker, excluded from curved segment count, bounds and interval attribution).
- `winding`: 0/1 corresponding to native EVEN_ODD/NON_ZERO.

Operation is `{"op":"...", "args":[...]}`: noop, reset (new fixture epoch), curve (six/eight coords), flatness (numerator), limit, parameters(flatness,limit), transform (four args), mode, reverse (reverse control order), close, winding. No arbitrary paths, supplied code, negative threshold/limit, NaNs, infinite values, large-coordinate precision pathologies, general affine matrix, multiple subpaths or live mutation.

Views refer to stage 0 (initial) or after a step, fixture, metric and target old/candidate/soft. Each step specifies old and 1–5 distinct choices, choice 0 proposed baseline. Example metrics: flattened_input, flattened_input_float, flattened_world, segment_count, leaf_intervals, leaf_input_native_sq_bits, leaf_input_exact_sq, leaf_world_exact_sq, leaf_world_midpoint_sq, root_input_exact_sq, root_input_infinite_line_sq, limit_unmet_count, strict_equal_split_count, world_exact_bound_exceeds_count, world_midpoint_exceeds_count, max_world_bound_sq, float_coordinate_loss_count, duplicate_world_endpoints, configuration, iterator_winding. Complete stage `state` includes every evidence field. Hex IEEE values record binary64 and binary32 overloads separately (signed zero normalized to +0 intentionally); only the selected mode's iterator input and world double vertices are compared. World float conversion not modeled. Output is deterministic JSON evidence bytes, not SVG or a drawing export.

Planner minimizes changed step sites, then changed observation values relative to proposal, then lexicographic choice indices. It completes every candidate at the first feasible edit depth. Cap 1..10000 (default 10000), cap before proof, infeasible, unsupported runtime or native discrepancy returns HOLD with no selected recipe. Oversize receipt is rejected. No optimum outside supplied choices.

## Geometry and measured differences

Native iterator, public QuadCurve2D/CubicCurve2D flatness, and double/float overloads are actually exercised. Dyadic interval [k/2^d,(k+1)/2^d] is reconstructed from the verified ordered output and independently derived controls. The native iterator does not expose its internal recursion depth; duplicate endpoints can make that attribution nonunique from vertices alone. The receipt labels interval and limit attribution as model reconstruction rather than native telemetry.

The model splits with strict native control-point-to-endpoint-**segment** squared distance < squared threshold, or stops at the limit. Exact rational projection and polynomial reparameterization independently verify that bounded geometric situation and output. Root control distances to the *infinite* line and segment are distinguished; degenerate infinite line is undefined. At equality, the tested runtime subdivides. Flatness zero subdivides even a straight/point curve to the explicit limit; repeated coordinates are not omitted. A separate native sweep checks the default constructor's depth 10 and 1024 lines for flatness zero on a straight curve; the portable planner itself limits explicit depth to 6.

The max squared control-point distance to each corresponding chord segment is a conservative upper bound for that leaf curve's distance to that chord (convex hull and convex distance). A bound **above** the tolerance does not prove geometric failure; a midpoint sample above tolerance is a concrete distance-to-its-own-chord witness. It is not a lower bound on distance to the entire flattened path, and not a Hausdorff-distance or global geometric-error claim. All exact bound and midpoint diagnostics are in the respective input or transformed world position space; in mode 1, world may exceed local tolerance even when every native leaf was accepted.

`limit_unmet_count` uses native strict comparison at reconstructed max-depth leaves, including equality and tolerance zero. `input_exact_bound_exceeds_count` is a distinct strict > exact bound test. Native/exact split comparison disagreements were zero in the bounded gate; no general precision or cross-version guarantee.

## Evidence and difference

The standard API supplies flattening but not a finite repair planner, exact rational corresponding-chord diagnostics or trace export. Prior KnotJoinBerth reduces exact B-spline knot multiplicity, CubicDock adjusts animated curve handles, CurveBakeBerth compares Godot cache resolution, SegmentCrossReceipt analyzes Line2D, and AffineInkBerth works on straight stroke transformation. This tool handles Java2D iterator threshold, coordinate space, recursion stops and endpoint traversal.

tests/oracle.py independently reparameterizes polynomial control nets on dyadic subintervals; runtime model uses de Casteljau midpoint splitting. tests/matrix.py four shards, tests/BezierSweep.java separately exercise public native APIs and source iterator order. tests/release.py checks CLI, standalone exported Java/Python replay, malformed inputs, boundaries and HOLD. See VALIDATION.md.

Official Java SE 21 references:
- [FlatteningPathIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/FlatteningPathIterator.html)
- [QuadCurve2D](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/QuadCurve2D.html)
- [CubicCurve2D](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/CubicCurve2D.html)
- [PathIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/PathIterator.html)
- [Path2D](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/Path2D.html)

MIT, retaining inherited scaffold notices. Independent implementation and public API experiments only; no JDK source copied.
