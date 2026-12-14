# unreal-skills

Practical guides for working in Unreal Engine and UEFN (Unreal Editor for Fortnite), written so that both people and AI coding assistants can follow them step by step. Each guide is a single Markdown file: hand it to your assistant as a skill, or read it yourself.

## Guides

| Guide | What it does |
|---|---|
| [Material graph organization](material-graph-organization.md) | Cleans up a material graph from editor Python: comment sections in a grid, named reroutes for long wires, orphan removal, pin-aligned wires, output node on the far right. Only layout changes; what the material does stays identical, with checks to prove it. Targets UEFN 44.00+, most of it works in stock UE5. |
| [Shader permutation reduction](shader-permutation-reduction.md) | Cuts the number of shaders your materials compile, following the rules Epic used to cut Fortnite's shaders by 68% (Unreal Fest Chicago 2026): If nodes instead of static switches, channel masks, minimal usage flags, per-instance usage overrides. Includes an audit script and a before/after change report. Notes what works in UEFN 44.00 and what is UE-only. |

More guides will be added over time.

## License

[CC BY 4.0](LICENSE): share and adapt freely, including commercially, with credit to @SpankySully and a link back here.
