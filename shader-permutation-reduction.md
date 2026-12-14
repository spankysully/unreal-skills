# Shader permutation reduction (Unreal / UEFN materials)

Source: the Unreal Fest Chicago 2026 talk **"Systemic Shader Reduction: How We Cut Fortnite's Shaders by 68%"** (Epic's rendering architecture team and Fortnite technical art). Fortnite went from about 1.95 M unique shaders (14.3 GB of PC bytecode) to about 623 K (4.4 GB). This guide paraphrases the talk's rules (it is not affiliated with or endorsed by Epic) for day-to-day material work; watch the talk for the full story (links at the end).

## Mental model: shaders multiply

Every material compiles one shader per **(material or static-permutation) × vertex factory type × shader type** (× quality level × shader model). Engineers own the vertex-factory and shader-type axes. Artists own the material axis, which has no upper bound. Two things widen it:

- **Usage flags** add vertex-factory rows. A default material is about 10 shaders; one with every usage flag on is about 186. A flag on a **parent** adds that row for **every child instance**.
- **Static parameters** (static switch, static bool, static component mask) make each distinct combination set on instances a **separate compiled material**. Every switch is a potential doubling.

Dynamic branches (If nodes on scalar parameters) cost a little GPU time and add **no** permutations.

## Authoring rules

1. **Static switch / static bool only when the branch:**
   - gates **texture samples** (low-end hardware has a limited sampler budget, so compiling unused samples out matters), or
   - holds **heavy math** with a high instruction count that most instances don't use.

   For everything else, such as which UV channel to use, a tint multiply or a choice between two simple blends, use an **If node** driven by a **scalar parameter**.
2. **Wiring the If node:** scalar parameter into **A**, a constant **0.5** into **B**. Connect **A > B** and **A < B**, and **leave A == B unconnected**: wiring the equals pin adds a threshold comparison cost, and the greater-than path already evaluates as greater-or-equal. A 0/1 scalar then picks a side.
3. **Enums for the instance UI (UE 5.8+):** materials support enumerations. Bind an enum to a scalar parameter so the material instance shows a named dropdown (e.g. `Multiply / Overlay`, `UV0 / UV1 / UV2`), and branch on it with If nodes. Fortnite keeps a set of generic enums (true/false, on/off, UV channels) shared by all materials. This gives a clearer UI than a static switch, with no permutation.
4. **Static component mask parameter: don't.** Use the dynamic **channel mask parameter** for a single channel. To merge several channels, `saturate(dot(Texture.RGB, MaskParam))`, where `MaskParam` is a float3 parameter with 1 in the channels you want and 0 in the others.
5. **Don't add static switches to "turn off" WPO / pixel depth offset.** Before UE 5.8 the engine guessed from the graph before translating it. A material compiled WPO/PDO/anisotropy/displacement shaders even when the switch fed zero, or when the pin went into an unhooked `SetMaterialAttributes`. 5.8 translates first and compiles only what is really used (`r.Material.UseShaderCompilationParameters`, default on). On older engines, disconnecting is cheaper than switching to zero.
6. **Usage flags: as few as possible on parents.**
   - Turn off the project setting that **automatically sets material usage flags in the editor**. Otherwise dragging a material onto a mesh type it doesn't support silently dirties the parent with a new flag.
   - **UE 5.8+: override usage flags on the material instance** that needs them (e.g. only the MI on a cloth skeletal mesh gets Used With Clothing). Turn the flag off on the parent, so siblings that don't need it inherit `false`.
   - **UI, Niagara and sprite materials:** turn off **Used With Static Mesh** (it is on by default) unless you really put them on static meshes.
   - Make UI materials with the Content Browser's **Create UI Material** entry (domain set, static-mesh flag off) rather than making a surface material and switching its domain afterwards.
   - Use the **Property Matrix** to bulk-edit flags across many materials or instances.
7. **Duplicating a parent copies its flags.** Fortnite's bespoke one-off materials inherited Niagara/Nanite/cloth flags they never used. After duplicating, audit and strip the flags.
8. **Keep master materials closed.** Don't solve every new look with "new material function behind a static switch, default false" in one master: Fortnite's cosmetic master reached 282 static switches and could no longer be opened. Cap the master at the most-used features (they picked the top 10 by counting enabled switches across all instances), and **duplicate the material** for real one-offs.

## Checking the cost

- **Material Editor (5.8+):** the viewport shows **Num Shaders** for the current platform (an upper bound; cook-time dedupe can lower it), plus a list of shaders by vertex factory and shader type. It updates live as you toggle usage flags and switches. Check it before and after a change.
- **Python (`unreal.MaterialEditingLibrary`, also present in UEFN 44.00):**
  - `get_num_shader_types(material)` and `list_shaders(material)` count shaders.
  - `get_statistics(material)` gives instruction counts.
  - `has_material_usage` / `set_material_usage_override` / `set_base_material_usage` read and set usage flags, including on instances (Epic extended `set_base_material_usage` to material instances for this cleanup).
- **Changing materials from a script:** always go through the before/after report in the appendix below. For each material it lists the flags removed and added, the instance overrides, the shader count before and after, and whether it saved. Run it with `dry_run=True` first, and report its totals to the user.
- **Which switches matter:** count, per parent, how many instances turn each static switch on. A switch that is on in almost every instance should become always-on logic. A switch that is almost never on should be split into a duplicate material. Recipe in the appendix below.

## Engine-side settings (full UE projects; UEFN creators can't set cvars)

| Optimization | Default in 5.8 | Setting |
|---|---|---|
| Vertex-shader dedupe (VS gets its own constant buffer) | yes | - |
| Drop inline GPU-skinning shaders (skin cache only) | no | `r.SkinCache.CompileShaders=2`, `r.SkinCache.Allow=1` |
| ISMs share the local vertex factory via GPU Scene | yes, with GPU Scene | `r.InstancedStaticMeshes.UseInstancedStaticMeshVertexFactory` |
| Compile only the material properties actually used (WPO/PDO/aniso) | yes | `r.Material.UseShaderCompilationParameters` |
| One shadow-depth VS with a dynamic light-type branch | yes | - |
| Fewer Slate (UI) shader permutations | no | `Slate.MaterialShaderMode=1` (dynamic) or `2` (hybrid, recommended) |
| Translucent base pass always uses the skylight path | yes | - |

## In UEFN

Probed in UEFN 44.00 (engine `6.0.0 ... Fortnite+Release-44.00`, 2026-12-14). You can't change engine cvars, so the engine-settings table above is UE-only (Epic's own defaults already apply to UEFN). The authoring rules are your whole lever:

| Item | UEFN 44.00 |
|---|---|
| If node instead of static switch / static bool; scalar into A, 0.5 into B, A==B empty | Yes (`MaterialExpressionIf`) |
| Channel mask parameter, dot-product channel merge | Yes (`MaterialExpressionChannelMaskParameter`) |
| Usage flags on materials, Used With Static Mesh off for UI | Yes |
| Per-instance usage override | Yes from Python: `MaterialEditingLibrary.set_material_usage_override` / `has_material_usage_override`. The instance-editor UI is not checked yet |
| "Automatically set usage in editor" | A per-material checkbox (`automatically_set_usage_in_editor`), not a project setting: untick it on your masters |
| Material enums (dropdown on the instance) | The scalar parameter has `enumeration` / `enumeration_index`, and `UserDefinedEnum` / `EnumFactory` exist. Whether a UEFN project may create and ship its own enum asset is **untested**: check before relying on it, and fall back to a 0/1 scalar |
| WPO/PDO "translate first" | Engine behaviour; nothing to set |
| Appendix scripts | Every `MaterialEditingLibrary` call it uses exists |
| Num Shaders readout, shader list, Create UI Material entry, Property Matrix | Editor UI, not checked yet |

## Appendix: scripts

### Audit: static switches and usage flags under one parent

Editor Python (UE 5.8 / UEFN 44.00). Uses only `unreal.MaterialEditingLibrary` calls listed in Epic's Python API. Status: the switch audit is written from the API reference and not yet run end-to-end. The change report's snapshot/CSV path was dry-run in UEFN 44.00 (2026-12-14); its apply and save path has not yet been run on a real change, so try it on a copy first.

What it reports for one parent material:

- how many instances turn each static switch **on**: always-on switches should become plain logic, rarely-on ones a duplicate material;
- how many distinct static-switch combinations exist, which is roughly how many material permutations the instances force;
- the shader count of the parent.

```python
import unreal
from collections import Counter

MEL = unreal.MaterialEditingLibrary
PARENT = "/Game/Materials/M_Master"   # your parent material

parent = unreal.load_asset(PARENT)
switches = list(MEL.get_static_switch_parameter_names(parent))
print(f"{PARENT}: {len(switches)} static switches, {MEL.get_num_shader_types(parent)} shader types")

def instances(mat):
    """Every material instance below mat, recursively (instances of instances too)."""
    out = []
    for ad in MEL.get_child_instances(mat):
        mi = ad.get_asset() if hasattr(ad, "get_asset") else ad
        if isinstance(mi, unreal.MaterialInstanceConstant):
            out.append(mi)
            out += instances(mi)
    return out

mis = instances(parent)
on_count, combos = Counter(), Counter()
for mi in mis:
    state = tuple(bool(MEL.get_material_instance_static_switch_parameter_value(mi, s)) for s in switches)
    combos[state] += 1
    for s, v in zip(switches, state):
        if v:
            on_count[s] += 1

print(f"{len(mis)} instances, {len(combos)} distinct static-switch combinations")
for s in sorted(switches, key=lambda s: -on_count[s]):
    pct = 100 * on_count[s] / max(1, len(mis))
    hint = "always on: make it plain logic" if pct > 95 else "rarely on: split into a duplicate" if pct < 5 else ""
    print(f"  {s:40s} on in {on_count[s]:5d} ({pct:5.1f}%)  {hint}")
```

Usage flags. In UE 5.8 an instance can override a usage flag. Fortnite's cleanup used two passes:

1. **Release branch:** for every instance, work out which flags it really needs from its references, and set them on the instance. Their reference rules:
   - Niagara: a Niagara system two references up (system → mesh → material);
   - Nanite: a direct static mesh with Nanite on;
   - Cloth: a skeletal mesh with mesh clothing assets.

   This is safe, because it only pins states that were already true.
2. **Main branch:** turn those flags **off on the parent**, so instances without the override inherit `false`. Then test.

Signatures (checked in UEFN 44.00):

- `set_base_material_usage(material, usage, value=True)`
- `set_material_usage_override(material_instance, usage, override=True, value=True)`
- `has_material_usage(material, usage)`
- `has_material_usage_override(material_instance, usage)`

`usage` is an `unreal.MaterialUsage.MATUSAGE_*` value.

### Before/after change report

Any script that **changes** materials (usage flags, switches, parents) goes through this helper, so you always get a record of what changed, what was saved and what it saved in shaders. Each row is one material: the flags before and after, the instance overrides, the shader count before and after, and whether the save succeeded. The report is printed and written as a CSV.

It runs in two steps (two separate bridge calls), because shaders recompile asynchronously and a count taken in the same tick is stale:

1. `apply(...)`: snapshot, change, save, and write the CSV with `shaders_after` empty.
2. `finish(csv_path)`: run a few seconds later. It re-counts the shaders and fills in `shaders_after` and `saved_shaders`.

```python
import unreal, csv, os, time

MEL = unreal.MaterialEditingLibrary
USAGES = [getattr(unreal.MaterialUsage, n) for n in dir(unreal.MaterialUsage) if n.startswith("MATUSAGE_")]
REPORT_DIR = os.path.join(unreal.Paths.project_saved_dir(), "ShaderReduction")  # outside Content: never synced
# (in UEFN this resolves to %LOCALAPPDATA%/UnrealEditorFortnite/Saved/ShaderReduction, shared by all projects)

def snapshot(mat):
    s = {"flags": sorted(u.name for u in USAGES if MEL.has_material_usage(mat, u)),
         "overrides": [],
         "shaders": len(MEL.list_shaders(mat))}
    if isinstance(mat, unreal.MaterialInstanceConstant):
        s["overrides"] = sorted(u.name for u in USAGES if MEL.has_material_usage_override(mat, u))
    return s

def apply(paths, change, label="change", dry_run=False):
    """change(mat) edits one material in place and returns a short note of what it did (or None for no-op)."""
    rows = []
    for p in paths:
        mat = unreal.load_asset(p)
        if not mat:
            rows.append({"asset": p, "note": "NOT FOUND"}); continue
        before = snapshot(mat)
        note = None if dry_run else change(mat)
        if note and isinstance(mat, unreal.Material):
            MEL.recompile_material(mat)
        elif note:
            MEL.update_material_instance(mat)
        after = snapshot(mat)
        saved = bool(note) and unreal.EditorAssetLibrary.save_loaded_asset(mat, only_if_is_dirty=False)
        rows.append({"asset": p, "note": note or ("dry run" if dry_run else "no change"),
                     "flags_removed": " ".join(sorted(set(before["flags"]) - set(after["flags"]))),
                     "flags_added": " ".join(sorted(set(after["flags"]) - set(before["flags"]))),
                     "overrides_after": " ".join(after["overrides"]),
                     "shaders_before": before["shaders"], "shaders_after": "",
                     "saved_shaders": "", "saved": "yes" if saved else "no"})
    os.makedirs(REPORT_DIR, exist_ok=True)
    out = os.path.join(REPORT_DIR, f"{label}_{time.strftime('%Y%m%d_%H%M%S')}.csv")
    with open(out, "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, fieldnames=["asset", "note", "flags_removed", "flags_added", "overrides_after",
                                          "shaders_before", "shaders_after", "saved_shaders", "saved"])
        w.writeheader(); w.writerows(rows)
    changed = sum(r.get("saved") == "yes" for r in rows)
    print(f"{label}: {changed}/{len(rows)} materials changed and saved. Report: {out}")
    for r in rows:
        print(f"  {r['asset']}: {r['note']}  -{r.get('flags_removed','')} +{r.get('flags_added','')}  saved={r.get('saved','no')}")
    return out

def finish(csv_path):
    """Second call, after shaders recompile: fills in shaders_after and the total saved."""
    with open(csv_path, newline="", encoding="utf-8") as f:
        rows = list(csv.DictReader(f))
    total = 0
    for r in rows:
        mat = unreal.load_asset(r["asset"])
        if mat and r["shaders_before"]:
            n = len(MEL.list_shaders(mat))
            r["shaders_after"], r["saved_shaders"] = n, int(r["shaders_before"]) - n
            total += r["saved_shaders"]
    with open(csv_path, "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, fieldnames=list(rows[0].keys())); w.writeheader(); w.writerows(rows)
    print(f"Shaders saved across {len(rows)} materials: {total}. Report updated: {csv_path}")
```

Example: turn off Used With Static Mesh on UI materials.

```python
SM = unreal.MaterialUsage.MATUSAGE_STATIC_MESH
def ui_no_static_mesh(mat):
    if isinstance(mat, unreal.Material) and MEL.has_material_usage(mat, SM):
        MEL.set_base_material_usage(mat, SM, False)
        return "Used With Static Mesh off"
csv_path = apply(["/MyProject/UI/M_Button", "/MyProject/UI/M_Panel"], ui_no_static_mesh, "ui_static_mesh_off")
# next call:  finish(csv_path)
```

Use `dry_run=True` first to see the "before" columns without touching anything. A row with `saved=no` and a change note means the save failed: check the log before trusting it.

## Sources

- Recording: https://www.youtube.com/watch?v=wobQ8ZKQpbc
- Epic Developer Community page: https://dev.epicgames.com/community/learning/tutorials/p4YLG/unreal-engine-systemic-shader-reduction-how-we-cut-fortnite-s-shaders-by-68-unreal-fest-chicago-2026
- Epic knowledge base, "Understanding Shader Permutations": https://dev.epicgames.com/community/learning/knowledge-base/6PxP/unreal-engine-understanding-shader-permutations

---

## License

This guide is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, as long as you give credit (@SpankySully) and link back here.
