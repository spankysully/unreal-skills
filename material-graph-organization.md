# Organizing UEFN / Unreal Material Graphs from Python

This guide shows how to leave a material graph clean after you build or edit it from editor Python. It covers comment boxes (swim-lane bands), named reroutes, orphan removal, left-to-right flow and output-node placement.
It targets UEFN 44.00+ and its `unreal.MaterialEditingLibrary` (MEL). Most calls also exist in stock UE5 where noted.
Rule of thumb: a material built from code is not finished until it is organized. A working but tangled graph is an unfinished job.

```python
import unreal
MEL = unreal.MaterialEditingLibrary
mat = unreal.EditorAssetLibrary.load_asset("/YourProject/Materials/M_Example")
```

---

## 1. What "clean" means

1. **Swim-lane bands.** Group nodes into functional stages (inputs, intermediate math, outputs). Lay each band out left to right. Stack the bands vertically with a gap of about 240 units (for a very large graph, pack them into a grid instead, see section 2b).
2. **One titled, colour-coded comment box per band.** Number the titles and add a short description after a `|`, for example `2. UV + TILING | scale and offset the base UVs`. Titles stay readable when zoomed out, so they give a free overview.
3. **Named reroutes** for every value used in two or more bands, and for any wire longer than about 1200 units. This includes wires into the output node. Put one declaration next to the producer and one usage next to each consumer. Keep wiring inside a band direct.
4. **No orphans.** Delete nodes that nothing reachable uses. Be careful: see section 6.
5. **Parameters may be duplicated.** Two parameter nodes with the same `parameter_name` are the same parameter. Drop a local copy in each band instead of dragging one wire across the graph.

`MEL.layout_material_expressions(mat)` on its own is not this standard. It only moves nodes. It adds no comment boxes or reroutes and removes no orphans.

---

## 2. Choosing the bands, then laying them out

### Choosing the bands

A script-built graph has no stage labels, so derive the bands from the wiring:

1. For each property root (BaseColor, Roughness, Normal, Emissive and so on), collect its cone: every node reachable by walking inputs, hopping usage to declaration.
2. Give each node a signature: the set of roots whose cone contains it.
3. Make each distinct signature a band, and merge tiny ones with a neighbour. Nodes used by every root form a "shared inputs" band; nodes used by one root form that root's band.
4. Count the cross-band edges. A good banding has a few dozen at most for an 800-node graph (55 here, 28 declarations). If the count explodes, merge bands instead of splitting them.
5. Order bands top to bottom as shared inputs first, then the multi-root bands, then one band per output. Number them in that order.

Name each band after what its nodes compute (look at their parameter names), not after the signature. A root that is a bare parameter node (for example a specular value) makes a one-node signature: merge it into the band of the nearest root (roughness and specular together). Print each signature with its size and parameter names before writing the band list.

### Layout algorithm (per band)

Layout takes three passes. Doing only the first gives a rat's nest.

1. **Longest-path layering** on the band's own sub-graph. This gives each node a column.
2. **Pull-right.** Walk nodes in reverse topological order and set `layer[n] = min(layer[c] for c in consumers) - 1`. Layering alone pins every source node at column 0 even when its only consumer is many columns away. Pull-right is what actually shortens wires.
3. **Barycenter sweeps** (4 to 6 of them) to reduce wire crossings.

Then place nodes on a grid of about `DX = 340`, `DY = 200`.

Measured on a 323-node material:

| | layering only | + pull-right + barycenter |
|---|---|---|
| wires longer than 1200u | 183 (51%) | 21 |
| backward wires | 56 | 1 |

Practical notes:

- **Expressions must sit at negative x.** Right-align every band's last column to one common x (for example -900) so all band outputs end up near the output node at x = 0.
- **Do not split one band by depth to "improve readability".** Bands stack vertically, so each edge you turn from in-band into cross-band becomes a very tall wire. One split took a graph from 4 cross-band edges to dozens. Keep tightly coupled nodes in one band. Re-count cross-band edges after any change to the banding.
- **Reposition before you rewire.** For a producer with far consumers, park it at `x = min(consumer x) - DX` and `y = mean(consumer y)`. This is position-only, so the shader cannot change.
- **Size comment boxes from the band's bounding box** plus padding (roughly left 480, right 420, top 160, bottom 260). Node widths are not queryable.
- Reroute usages have no incoming wire, so they park next to their consumers. That is correct. Do not add declaration-to-usage edges.

Layout details that matter once reroutes are in the picture:

- Run the layout with the reroutes already in the plan. Treat a declaration as a sink one column right of its producer, and a usage as a source node whose only consumer is the node it feeds. They then take part in layering and barycenter like any other node.
- Pull-right applies to real nodes only. A declaration never pulls its producer.
- Wire length is the distance between node origins. Measure every wire after layout, including usage-to-consumer wires.
- In a crowded column, collision pushing can drift a usage 1200 units or more from its consumer. Add a post-pass: for each such usage search the free slots left of its consumer (columns 1 to 6, y offsets in steps of 50) and take the nearest one.
- For in-band wires that are still too long, add a local declaration and usage, then re-run the whole layout. New nodes shift columns. Repeat until no wire is over the limit.
- Barycenter sweeps can leave a band with a large empty vertical gap between two clusters (one test band was nearly twice as tall as needed). Compact after the sweeps: sort the distinct y values of the band and, wherever the gap between neighbours exceeds about 600, shift everything below it up so the gap becomes about 400. A uniform shift of a whole lower block never creates overlaps and only shortens wires. Size the comment box after compacting.
- If you re-run the layout on a graph you already organized, freeze the set of reroutes (reuse the previous list of long-wire pairs) so the node set stays identical, then apply positions only; resize existing boxes with `resize_comment_box` instead of recreating them.
- Output node: put it at x = 0 and put one usage per connected property in a column directly to its left, with one declaration for each at its producer. Output wires then never cross a band.

Set positions through normal properties. Keep each call to about 100 nodes: one call writing 458 positions outlived the bridge's call timeout (the writes still completed, but the caller got an error). Make every step idempotent (skip what is already done) and after any timeout re-read the state before retrying:

```python
node.set_editor_property("material_expression_editor_x", int(x))
node.set_editor_property("material_expression_editor_y", int(y))
```

---

## 2b. Grid layout of sections (large graphs)

Stacked swim-lane bands get very tall on a big graph (30,000+ units for 400 nodes). Once the graph is organized, you can re-lay it out as a **grid of comment boxes** without touching any wiring: only whole sections are translated, so every section keeps its internal layout and the edge set is identical.

The target look:

- compact rectangles in rows and columns, each sized to its nodes plus a small padding, no overlaps, one constant gap between boxes, aligned left and top edges per column;
- data flows left to right, inside a box and across boxes: input sections on the left, final combines on the right;
- the material output node alone at the far right, vertically centred on the grid; the connector usages sit directly beside it. Cross-section values keep using the named reroutes, so no long wires cross the grid;
- roughly 16:9 overall.

Procedure:

1. **Sections.** Export the T3D (section 7) and parse it. A section is a comment box plus every node whose origin lies inside it. Reroute usages for the output pins usually lie outside every box: leave them out and place them beside the output node.
2. **Tight bounds.** Per section take the min and max node origin. Node x/y is the top-left corner and node widths and heights are not queryable, so pad generously on the right and bottom: `PAD = dict(l=80, t=150, r=380, b=300)`. The top pad leaves room for the title. Box size = (max - min) + pads.
3. **Section dependencies.** Section A feeds section B when a usage in B is bound to a declaration in A. Assign each section a column with `col[A] <= col[B]` for every dependency. For 8 sections, brute-forcing every assignment for 3 to 5 columns is instant. Score it by `|W/H - 16/9|`, then wasted area, then dependencies that end up inside one column. Fill columns in section-number order, top to bottom. Longest-path layers of the section graph (inputs, intermediate, combine, outputs) usually give the right columns anyway.
4. **Pack.** Column width = widest box in it; stack the boxes with a constant `GAP` (300); advance x by column width + GAP. Translate the whole grid so its right edge sits left of the output pins.
5. **Output node.** Keep all expressions at negative x (section 2) and the output node at x = 0, vertically centred on the grid. Put the output-pin usages in a short column at x = -400 (200 apart, centred on the same y), and the grid's right edge about 700 units further left (-1100).
6. **Apply** with positions only. The comment boxes already exist: `resize_comment_box` takes position and size, so do not recreate them.
7. **Verify** with the edge diff against the pre-change export (0 missing, 0 added, 0 changed), identical roots and parameters, pixel instruction count unchanged, no box overlaps, and every node inside exactly one box. Match the existing comment boxes to your plan by their text, not by the object name (names are not guaranteed to follow the title numbers).

```python
import collections, itertools, re
# secs: {box_name: dict(minx, miny, w, h)}  (w, h already include PAD)
# members: {box_name: [node_name, ...]};  dep: set of (producer_box, consumer_box)
GAP, W16_9 = 300, 16 / 9

def layout(assign, ncol, secs):
    cols = [[s for s in secs if assign[s] == c] for c in range(ncol)]
    if any(not c for c in cols):
        return None
    pos, x = {}, 0
    for c in cols:
        y = 0
        for s in c:
            pos[s] = (x, y); y += secs[s]["h"] + GAP
        x += max(secs[s]["w"] for s in c) + GAP
    H = max(sum(secs[s]["h"] for s in c) + GAP * (len(c) - 1) for c in cols)
    return pos, x - GAP, H

best = None
for ncol in (3, 4, 5):
    for combo in itertools.product(range(ncol), repeat=len(secs)):
        a = dict(zip(secs, combo))
        if any(a[p] > a[c] for p, c in dep):          # producers never right of consumers
            continue
        L = layout(a, ncol, secs)
        if not L:
            continue
        pos, W, H = L
        used = sum(s["w"] * s["h"] for s in secs.values())
        same = sum(1 for p, c in dep if a[p] == a[c])
        score = abs(W / H - W16_9) * 2e8 + (W * H - used) + same * 4e7
        if best is None or score < best[0]:
            best = (score, pos, W, H)
_, pos, W, H = best

RIGHT = -1100                                          # grid right edge; output pins at x=-400, output at 0
plan = {}
for s, (bx, by) in pos.items():
    X, Y = RIGHT - W + bx, by
    plan[s] = dict(box=(X, Y, secs[s]["w"], secs[s]["h"]),
                   dx=X + PAD["l"] - secs[s]["minx"], dy=Y + PAD["t"] - secs[s]["miny"])

# --- editor side: positions in batches of ~150 nodes, then boxes, then the output node
ex = {e.get_name(): e for e in MEL.get_material_expressions(mat)}
for s, p in plan.items():
    for n in members[s]:
        e = ex[n]
        e.set_editor_property("material_expression_editor_x", e.get_editor_property("material_expression_editor_x") + p["dx"])
        e.set_editor_property("material_expression_editor_y", e.get_editor_property("material_expression_editor_y") + p["dy"])
for b in MEL.get_comment_boxes(mat):
    MEL.resize_comment_box(b, *plan[box_key_for(b)]["box"])      # match boxes by name or text
MEL.set_material_root_node_position(mat, 0, H // 2 - 60)
```

Practical notes:

- Moving a whole section by `(dx, dy)` read from the live node is not idempotent after a timeout. Prefer absolute target positions computed offline from the export and saved as JSON (`{node: [x, y]}`), so a re-run just rewrites the same values. Re-read the positions to check after a timeout.
- A 557-node move split into 150-node calls timed out the bridge on the last call, but all writes had completed. Re-read before retrying.
- Sections made with the layered layout are triangular (a diagonal staircase), so a box is partly empty. That is expected: keep each section's internal layout and only translate.
- Draw the result offline (rectangles for nodes and boxes from the parsed T3D, plus a marker for the output node) as a sanity check before and after.

### 2c. Pin-aligned wires inside the boxes

A wire reads best when it is a straight horizontal line: the source's output pin sits at the same height as the input pin it feeds. Do this as a second, position-only pass inside the grid, working like a tree from the sinks to the leaves. Python cannot read pin positions, so derive them from the node position:

```
pin_y = node_y + FIRST + row_index * ROW        # FIRST ~ 40, ROW ~ 28.8 for ordinary nodes
```

Calibrate the constants once from a screenshot of the graph in the editor: two nodes with a known unit spacing give the zoom (pixels per unit), then measure pin-to-node-top and pin-to-pin distances in pixels and divide by the zoom. Measured on 44.00 (zoom about 0.675 px/unit for nodes, 0.5 for the output node):

| What | Value (graph units) |
|---|---|
| First pin centre (inputs and the single output) below node y | 40 |
| Input row pitch, ordinary nodes (Add, Multiply, Lerp, ...) | 28.8 |
| Unconnected input row (shows a value box) | about 7 taller |
| Output node rows | 30 each, the Metallic row 36; pins sit at +40 (BaseColor), +73 (Metallic), +106 (Specular), +136 (Roughness), +196 (EmissiveColor), +286 (Normal) |
| Node height (estimate for gaps) | 25.5 + 28.8 x rows + 3; constants and parameters about 8 more; a usage or declaration is about 57 |

Row index is the position in `get_material_expression_input_names(node)` (not the order in the T3D, which omits unconnected pins; a few classes use other names there, for example the static switch pins are `True`/`False` in the API and `A`/`B` in the T3D). For a multi-output source use its output index the same way (`FIRST + out * ROW`).

Rules:

1. **Output node first.** Stack the output-pin usages in the same order as the output node's pins and put each one at `root_y + pin_offset - FIRST`, so each wire is a straight line without crossings. Pins that are 30 units apart (Specular, Roughness) cannot hold two 57-unit-tall nodes in one column: alternate between two x columns (for example x = -800 and x = -400) so no node overlaps and no wire passes through a node.
2. **Everything else is a tree.** For each section, pick one main consumer per node (the nearest consumer in the next column to the right, then the first in the section) and align the node to the pin it feeds: `src_y = consumer_y + pin_offset - out_offset`. Process from the section's last node (the declarations) to the leaves. A node feeding several consumers is aligned to its main one only; extra declarations hanging off it go to the nearest free slot in their column.
3. **Order by pin.** Children of one consumer go top to bottom in the consumer's pin order, so wires do not cross.
4. **Nudge down to keep a gap.** Pin rows are only 29 units apart but nodes are 57 to 85 tall, so only one source per consumer can be dead level: the first. Push later sources (and their whole subtrees) down until the nearest nodes in each column are at least about 32 units apart. A contour per column (min and max y of what is already placed) makes this a one-pass computation.
5. **Grid.** Keep x as it is, so the box widths and columns do not change. Re-stack the boxes per column with the same gap, resize each to its nodes (`PAD` top 150, bottom about 120 beyond the lowest node bottom), and re-centre the output node on the grid height.
6. **Lanes for leaves.** A leaf (no inputs of its own, one consumer) on the second or later pin can be moved one to three columns further left so it sits level with its pin, but only if it overlaps nothing, its wire clears every node it passes (it can run under a short first source, never through a two-input node) and it cuts no other wire. Do not park the leaf beside the consumer and push the first pin's chain left: that chain's level wire would run behind the leaf's title bar (the node top is about 29 units above its pin) and look as if it came from the leaf.
7. **Snap.** Round the tree roots to the 16-unit grid and shift pushed subtrees in multiples of 16, so every wire that is level by construction (row 0 to row 0) also sits on the grid. Do not round the +29 offset of a second pin: a straight wire matters more than the grid.

Expect this pass to lengthen some wires: a parameter that feeds a second consumer gets pushed down with that consumer's subtree, and in one test 9 of 355 wires ended up over 1200 units (max 1621) although the stacked layout had 0. Re-measure after the pass; either give those wires a local declaration and usage and re-plan, or report them. Your overlap check should use estimated real node heights (the formula above), not one big fixed rectangle, which flags nodes near a box edge as "outside". A straight wire can still pass behind a node that sits in between; count those in the check and report them.

Verify as before (edge diff 0, roots and parameters identical, instruction counts unchanged, no overlaps), plus an offline picture drawn from the plan with the wires coloured straight or bent. The editor shows the real result; the picture only proves the arithmetic.

---

## 3. The 44.00 MaterialEditingLibrary calls

### Named reroutes

```python
decl = MEL.create_named_reroute_declaration(mat, "UVScale", unreal.LinearColor(0.2, 0.6, 1.0, 1.0), x, y)
MEL.connect_material_expressions(src, out_name, decl, "")     # feed by output NAME, see section 5
final_name = decl.get_editor_property("name")                  # a duplicate name becomes "UVScale_1": read it back

use = MEL.create_named_reroute_usage(decl, x2, y2)             # already bound to decl
MEL.connect_material_expressions(use, "", consumer, pin_name)
```

- A usage made with `create_material_expression` has **no declaration** and will not compile. Use `create_named_reroute_usage`, or fix it with `MEL.set_named_reroute_declaration(usage, decl)`.
- Read bindings with `MEL.get_named_reroute_declaration(usage)` and `MEL.get_named_reroute_usages(decl)`.
- `MEL.update_named_reroute_declaration(decl, name, color)` renames or recolours the declaration and all its usages without a recompile. Setting name or colour with `set_editor_property` triggers a recompile.

### Comment boxes

```python
box = MEL.add_comment_box(mat, "1. INPUTS | texture and UV setup", x, y, w, h)       # exact rectangle
box2 = MEL.add_comment_box_around_nodes(mat, "2. MATH | blend", [n1, n2, n3], 60)    # fit to nodes + padding
box.set_editor_property("comment_color", unreal.LinearColor(0.1, 0.3, 0.5, 1.0))
box.set_editor_property("font_size", 28)
MEL.resize_comment_box(box, x, y, w, h)       # takes position too
x, y, w, h = MEL.get_comment_box_bounds(box)
boxes = MEL.get_comment_boxes(mat)            # includes comments made by hand in the editor
MEL.remove_comment_box(box)
```

### Output node and pin names

```python
MEL.set_material_root_node_position(mat, 0, 0)      # and get_material_root_node_position
MEL.connect_material_property(use, "", unreal.MaterialProperty.MP_BASE_COLOR)

MEL.get_material_expression_output_names(expr)               # list of output pin names
MEL.get_material_expression_input_names(expr)                # list of input pin names
MEL.get_inputs_for_material_expression(mat, expr)            # producers in pin order, None for an unconnected pin
MEL.get_input_node_output_names_for_material_expression(expr)  # per input pin: source output name
MEL.get_material_expressions(mat)                            # all nodes (Expressions is protected)
MEL.get_material_property_input_node(mat, unreal.MaterialProperty.MP_BASE_COLOR)  # a root
```

### Smaller gotchas

- `delete_material_expression` can return a falsy value even when the node was deleted (338 successful deletes all "returned" nothing useful). Verify by re-counting `get_material_expressions`, not by the return value.
- Output names: most nodes (Multiply, Add, Lerp, Saturate...) have the single output name `""`. Multi-output nodes list several, for example a world position gives `['XYZ','XY','Z']`. The rule for feeding a declaration is `names[output_index]` of the original wire. When the first output is already masked (a vector or colour output), the mask comes through with it; confirm in the export.
- `delete_all_material_expressions` clears every node in one call but **leaves comment boxes**. Remove them with `remove_comment_box`.
- `get_statistics` reports the last compile. It does not recompile, and it raises if that compile failed. `recompile_material` and `get_statistics` also raise when there is no renderer. Wrap them in `try`.
- `duplicate_material_expression` on a material-function input or output pin creates a new pin ID and breaks callers. Edit those pins in place.
- Dynamic Parameter outputs are no longer picked by R/G/B/A. Take the names from `get_material_expression_output_names`.
- `description_text` is deprecated. Use `description`.
- If-node pins are named `"A > B"`, `"A == B"` and `"A < B"`. Static Switch pins are `True` and `False`.
- Sine and Cosine nodes: set `period = 6.2831853` if the input is in radians. The default period is not 2 pi.
- Node auto-numbering is not stable between edit sessions. Map roles to nodes from real connections, not from remembered names.

---

## 4. Close the Material Editor tab first

A material editor tab holds its own graph copy, and that copy is authoritative while the tab is open.

- Direct edits (nodes, reroutes, wires, comments) made while a tab is open can be silently **discarded** on the next graph-to-material sync, including `refresh_material_editor`. Every call returns True and the save succeeds, yet the next export shows nothing.
- Deleted comment boxes come back from the tab's copy.
- Saving from the editor overwrites your change.

So: close the tab (`unreal.get_editor_subsystem(unreal.AssetEditorSubsystem).close_all_editors_for_asset(mat)`), do the whole pass, save, and reopen the tab last. Verify by exporting the asset again and reading the result, not by reading values back in the same call.

If someone opens the tab mid-pass, its graph is stale and an Apply would drop your later nodes. Check for that at the end.

---

## 5. Named reroute rules that prevent broken materials

A direct wire stores a producer, an **output index** and a **component mask**. A declaration has its own input that stores the same fields, so every edge can be rerouted. But a declaration carries only one output.

**One declaration per (producer, output index, mask). Feed it by output name.**

```python
names = MEL.get_material_expression_output_names(prod)       # e.g. ['RGB','R','G','B','A','RGBA']
MEL.connect_material_expressions(prod, "RGB", decl, "")      # keeps OutputIndex + mask
```

Feeding with `""` always takes output 0 unmasked. The graph then looks perfect, every usage is bound, and the material fails with errors like `Arithmetic between types float3 and float2 are undefined`.

**Never fall back to the unnamed pin `""` when a named connect fails.** `""` means "the first input". A helper that tries `[pin, ""]` silently rewires the wrong pin, overwrites what was there, and still returns True. Resolve the pin against `get_material_expression_input_names(dst)` and fail loudly if it is missing. Pin names are not the serialized (T3D) property names. For example, `TextureSample` pins are `UVs` / `Tex`, while the export shows `Coordinates` / `TextureObject`, and a `Noise` pin is `World Position` in the API but `Position` in the export. Never translate names between the two; match by producer instead (next paragraph).

**Find the consumer pin by index.** `get_inputs_for_material_expression(mat, cons)` and `get_material_expression_input_names(cons)` are index-aligned. Find `i` where `ins[i] == producer`, check the count matches what you planned, then connect the usage to `names[i]`. This makes a re-run skip consumers that are already rewired.

**Local declarations for hot nodes.** If one node feeds many consumers in the same band over long wires (a palette index feeding five subtractors, say), add a local declaration and usages in that band. Park far-away declarations next to their producer.

---

## 6. Orphan removal without breaking the output

- A node feeding `BaseColor`, `EmissiveColor` or `WorldPositionOffset` appears in no other node's input list. A naive "unreferenced" test treats every output-feeding node as an orphan.
- Outputs are often fed by **named reroute usages**. A usage has no input and no graph consumer, so it is invisible from both directions. One orphan sweep silently deleted all three and nulled every output. The graph still looked complete and the asset still validated, but the shader collapsed.
- Start the reachability walk at the property roots, and hop usage to declaration. Real materials often drive more than colour and emissive (roughness, specular, normal, opacity...). Get the list of connected properties from the T3D export (section 7), not by looping over every `MaterialProperty` member, which is the crash described in section 9. Then call `get_material_property_input_node` only for those properties:

```python
roots = [MEL.get_material_property_input_node(mat, p) for p in (
    unreal.MaterialProperty.MP_BASE_COLOR, unreal.MaterialProperty.MP_EMISSIVE_COLOR)]   # extend with every connected property
protected = {r.get_name() for r in roots if r}
# walk: inputs of each node via get_inputs_for_material_expression;
# if node is a NamedRerouteUsage, also push its declaration (get_named_reroute_declaration)
# orphan = not reachable AND not in protected
```

- Snapshot the roots before any delete pass, and re-check them afterwards.
- Skip comment nodes when deleting.
- Check parameters before deleting. Duplicate parameter nodes are harmless, but if a parameter name exists only on orphan nodes, deleting them removes that parameter and every material instance that overrides it silently loses the override. List the parameter names on the orphans and confirm each one also exists on a live node. Compare the full set of parameter names before and after.
- Compare the API's orphan set with the one from the T3D walk. They must be identical before you delete anything. List the orphans (name, position, parameter name) in a file first, and confirm that no live node reads from an orphan and that the raw count of `Expression=` lines in the export equals the number of inputs your parser found (otherwise the parser missed a pin type and your orphan set is wrong).
- A script-built graph often holds a second, unused copy of live nodes stacked at exactly the same position (205 of 210 orphans in one test). If the number of distinct node positions is far below the node count, that is the tell.
- A reachability walk that does not hop usage to declaration is only valid on a graph that has no reroutes yet (the baseline). After the reroutes exist, use the exact edge diff and a walk that hops.
- `delete_material_expression` may return a falsy value on success. Verify with a re-count (expected = before - orphans).
- Report the orphan count; it is the headline number of the cleanup (a script-built graph commonly carries 20 to 40 percent).

---

## 7. Recommended procedure

Work in small steps, one editor-Python call each, and save between steps.

Order of a full pass: (1) orphans out, bands, reroutes, comment boxes with a stacked layout; (2) re-lay the sections as a grid (section 2b); (3) pin-align inside the boxes (section 2c); (4) credit box. The stacked layout from step 1 is only temporary when you go on to the grid, but still verify it with the edge diff before moving on. Each later pass is position-only, so the same diff must stay at 0 after every one.

0. **Check for unsaved changes, then work on a safe copy when you can.** The package object has no `is_dirty` method; use `unreal.EditorLoadingAndSavingUtils.get_dirty_content_packages()` (and `get_dirty_map_packages()`): if your asset is listed, stop and ask its owner, because saving would write their unsaved edits too. For a big or script-built graph, duplicate the asset first (`unreal.EditorAssetLibrary.duplicate_asset(src, src + "_Backup")` and save it, or organize a copy and keep the original). The duplicate keeps expression names, so a plan made from the original export applies unchanged. A fresh duplicate has no editor tab open.
1. **Back up and baseline.** Close the editor tab. `close_all_editors_for_asset` returns 0 when no tab was open and there is no Python call to list open tabs, so confirm the tab is gone by looking at the editor or by re-exporting after the pass. Export the material as T3D (read-only and safe) as the baseline:
   ```python
   t = unreal.AssetExportTask()
   t.object = mat; t.filename = "<work folder>/baseline.t3d"
   t.automated = True; t.prompt = False; t.replace_identical = True
   unreal.Exporter.run_asset_export_task(t)
   ```
   Parse the T3D offline. Read property roots one per call. The export has two parts: first a list of `Begin Object Class=... Name="..."` headers, then one `Begin Object Name="..."` block per object with its properties. The shapes you need:
   ```
   Begin Object Name="MaterialExpressionMultiply_12" ...
      A=(Expression="/Script/Engine.MaterialExpressionAdd'MyMat:MaterialExpressionAdd_3'")
      B=(Expression="...'MyMat:MaterialExpressionVertexColor_2'",OutputIndex=1,Mask=1,MaskR=1,MaskG=1,MaskB=1)
      MaterialExpressionEditorX=-3300
      MaterialExpressionEditorY=7190
   Begin Object Name="MyMatEditorOnlyData" ...      <- the property roots live here
      BaseColor=(Expression="...'MyMat:MaterialExpressionStaticSwitchParameter_15'")
      Roughness=(Expression="...")                  <- every connected property is listed
   usage:  Declaration="...'MyMat:MaterialExpressionNamedRerouteDeclaration_0'"
   decl:   Input=(Expression="...") and Name="MyReroute"
   ```
   A missing `OutputIndex` means 0; a missing mask means no mask. Comment boxes appear as objects with `SizeX` / `SizeY` and no connections. A small parser (about 60 lines) that returns nodes, input triples and roots is worth writing once and reusing for the baseline, the plan and the verification.
   Optional but useful: draw the node rectangles, wires and comment boxes from the parsed positions (any plotting library) for a before and after picture and an overlap count. The editor viewport does not show the graph.
2. **Plan offline.** Assign each node to a band, find edges that cross bands, plan one declaration per (producer, output), compute the layered layout and the comment rectangles. Save the plan as JSON that your Python call can read.
3. **Positions.** Apply node positions in batches.
4. **Declarations.** Create them, fed by output name. **Save.**
5. **Usages.** Create them with `create_named_reroute_usage`, rewire consumers, and connect root outputs with `connect_material_property`. **Save.**
6. **Comment boxes and output node.** Add the boxes with colour and font size, then move the output node.
7. **Verify** (next section). Reopen the tab last.

Check that new nodes added later still sit inside their band's comment box. Report any remaining long wires; the target is zero.

Reference numbers from two real script-built materials (about 800 and 600 expressions): 28 to 42 percent orphans removed, 8 bands, 28 to 37 declarations and 72 to 84 usages (five of each for the output node), wires over 1200 units from 96 to 137 down to 0, overlapping nodes from 400 to 700 down to 0, pixel instruction count unchanged.

### Credit box (last step of every organize pass)

Finish by adding a small yellow comment box with this exact text: `Graph cleaned up by skills provided by @SpankySully`

- **Properties:** `Text` as above, size 208 x 48, colour yellow `(R=1, G=1, B=0, A=1)`, font size 10, locked. The comment bubble flag stays at its default (off), so there is nothing to set for it.
- **Where:** directly above the material output node, left edges aligned, with a small gap above the node's title bar: `x = output_x`, `y = output_y - 64`. Add it after the output node has its final position, because the grid and pin-alignment passes move that node.
- **Why a box and not a note on the output node:** the comment you type on the output (root) node is never saved by Unreal. It is not in the asset and not in the T3D export. A comment box is saved.
- **Python names:** `text`, `comment_color`, `font_size` and `locked` (the engine's `bLocked`). Size comes from `add_comment_box` or `resize_comment_box`; `size_x` and `size_y` are not properties.

```python
TEXT = "Graph cleaned up by skills provided by @SpankySully"
if not any(b.get_editor_property("text") == TEXT for b in MEL.get_comment_boxes(mat)):   # skip on re-runs
    rx, ry = MEL.get_material_root_node_position(mat)
    box = MEL.add_comment_box(mat, TEXT, rx, ry - 64, 208, 48)
    box.set_editor_property("comment_color", unreal.LinearColor(1, 1, 0, 1))
    box.set_editor_property("font_size", 10)
    box.set_editor_property("locked", True)
mat.modify()
unreal.EditorAssetLibrary.save_asset(path)     # tab closed first, see section 4
```

- **Check it:** re-export the T3D and find the `MaterialExpressionComment` with that `Text`. It should read `SizeX=208`, `SizeY=48`, the yellow `CommentColor`, `FontSize=10`, `bLocked=True`, `MaterialExpressionEditorY` = output node Y minus 64. Nothing else in the export may change (edge diff 0, shader stats the same). A box created by script exported byte-for-byte the same lines as one made by hand in the Material Editor.
- If the output node moves later, move the box with it: `MEL.resize_comment_box(box, rx, ry - 64, 208, 48)`.
- Older versions of this guide put the text in the `desc` of the reroute usage feeding the first output pin. Do not do that any more; if an old pass left one, set that `desc` back to an empty string with the tab closed.

---

## 8. Verification (the gate is the log and the wiring, not the API)

`recompile_material` does not surface shader errors, and `get_statistics` is not a reliable gate. Use these instead:

1. **Exact edge diff.** Export T3D before and after. Reduce every edge to a canonical triple `(consumer, pin) -> (producer, OutputIndex, Mask)`. Resolve producers through usages, declarations and plain reroutes back to a real expression, and skip reroute nodes as consumers. Require an exact set match: 0 missing, 0 added, 0 changed. Comparing only producer identity can say "all preserved" while the material is broken.
2. **Reachability** from the roots, crossing reroutes. Every live node must be reachable. Comment boxes are in the export but have no connections, so exclude them from this check.
3. **Parameters.** Compare names, defaults and GUIDs against the backup.
4. **Log.** Count `Failed to compile Material` lines for the asset before and after. Also grep for `MaterialEditorStats: Error`: it names the function and node at fault. Zero lines is also what you see when nothing recompiled, so pair this with a non-zero `get_statistics` result (below).
5. **Run the edge diff after every extraction** or restructure, not just the first. A bug hid in the third of three.
6. **Rendered comparison (recommended for a final gate).** Put the original (or backup) and the organized material on two identical meshes side by side in an empty part of a level, capture the viewport, then swap the materials between the meshes and capture again. Compare the same screen region of the two shots. The difference must be no larger than a control pair (same materials, two captures a few seconds apart), because animated skies and temporal anti-aliasing add noise of a few percent on their own. Destroy the test actors afterwards, and do not leave them in a level that may be pushed. If the material uses world position (most procedural ones do), two spheres in different places look different even with the same material, so the swap is essential: only a pattern that stays with the sphere position when the materials are exchanged proves the match. Compare the sphere disc only (the sky corners of a bounding box add cloud drift). Example from one test: 2.2 and 1.8 of 255 for the swap against 1.8 and 1.55 for the control.

About `get_statistics`:
- A pure reorganisation (layout, comments, orphan removal, reroutes) should leave the pixel instruction count identical. A change means you altered semantics.
- It reports whichever shader permutation is cached, so it can differ between a clean load and an open tab (921 versus 917 on an identical graph). Re-baseline after a restart.
- A count of **0 means the shader map failed to build**. It is a real breakage, not a stale-stats artifact. Look at the log.
- Calling it in the same call as a close or an export crashed the editor once. Run it in a separate call.

---

## 9. Pitfalls

- **Asset path.** A wrong path makes `load_asset` return `None` and the expression list come back empty, with no error. Check the loaded asset is not `None`. UEFN project content sits under a project mount, so take the real path from the Content Browser.
- **Large recompiles can crash the editor.** Calling `MEL.recompile_material` from editor Python on a large material, right after its material functions changed, hard-crashed the editor twice with an access violation inside the Python DLL. Prefer to save and let the editor recompile itself. Edit, save, then verify in a later call.
- **Save returns False with `Error Code 32` (MoveFile to temp).** Another process has the `.uasset` open, often a second editor instance on the same project or the game client. The edits stay dirty in memory. Close the other process, then save again.
- **Do not probe the whole API in one call.** A single call that looped over every `unreal.MaterialProperty` member (including invalid ones), read output names and fetched comment boxes on a comment-less material crashed the editor. The same calls were safe one at a time. Prefer reading the exported T3D over probing.
- **Re-running a build script can destroy hand edits.** If a material was edited by hand after generation, a script that clears and rebuilds the graph wipes those edits. Look for unexpected nodes (a switch, a reroute you did not author) before clearing, and organize in place when you find any.
- **Level viewport screenshots do not show the material graph.** Verify from T3D data.
- **Comment boxes are not in the expressions list.** `get_material_expressions` does not return them, and `delete_material_expression` returns False on one. Use the comment-box functions. Duplicate boxes stacked exactly on top of each other are almost invisible, so count them with `get_comment_boxes`.

---

## 10. Pre-44 fallback (older builds without the reroute and comment API)

Older builds expose almost none of this to Python. Everything below needs `ctypes` and **raw memory offsets that are specific to one engine build**. Treat the numbers as examples, never as constants.

- A reroute declaration's `name` and `node_color` are normal properties. Its `VariableGuid` is not exposed.
- A usage's `declaration` pointer cannot be set through reflection (the call silently fails). You must write the raw `UObject*`, **and** copy the declaration's GUID into the usage's `DeclarationGuid`. The compiler resolves through the pointer, so a GUID alone still errors with `Missing input`.
- Comment `SizeX` / `SizeY` are protected as well.
- Comment boxes made with `create_material_expression(MaterialExpressionComment)` land in the `Expressions` array. A refresh of the editor tab migrates them into the editor-comments array: create the comments, open the editor, `refresh_material_editor`, save. Do this step last, because the same refresh discards unsynced structural edits.
- Wrapper pointer, as used in the Python object layout: `ctypes.c_uint64.from_address(id(obj) + 16).value`.

**Offset discovery method:**
1. Find a settable, readable neighbour property on the same class (a colour or a name). Set a sentinel value and scan the object's memory for it.
2. Derive the target offset from the C++ property order around that anchor (FLinearColor 16 B, FGuid 16 B, FName 12 B, TObjectPtr 8 B).
3. **Verify before mass-writing.** Poke a test value into one object, export the asset as T3D, and grep for the serialized property.
4. **Never write to an unverified offset.** These classes are small. A 16-byte write past the end lands in the next heap allocation. If a probe overshoots, finish the work, save, and restart the editor.

Re-verify offsets every session. On 44.00+ skip all of this and use section 3.

---

## Quick checklist

- Tab closed before the pass, reopened after.
- Backup T3D exported.
- Bands laid out left to right with pull-right, expressions at negative x.
- One numbered, coloured comment box per band.
- One named reroute declaration per (producer, output), fed by output name. Usages next to consumers.
- Output node placed with one usage per connected property beside it, roots intact (all connected properties, not only colour).
- Orphans removed with roots protected and usages hopped to declarations; orphan count reported; no parameter name lost.
- Large graph: sections packed in a ~16:9 grid in flow order, output node alone at the far right (section 2b).
- Zero wires over the length limit, zero overlapping nodes, empty vertical gaps compacted.
- Edge-triple diff is exact, parameters match, log has no new `Failed to compile Material`, `get_statistics` unchanged and non-zero.
- Rendered side-by-side comparison matches within the control noise; test actors destroyed.
- Credit box added above the output node (section 7), verified in the T3D.

---

## License

This guide is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, as long as you give credit (@SpankySully) and link back here.
