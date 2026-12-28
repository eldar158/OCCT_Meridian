# Meridian OCCT source archive

Use [main](https://github.com/eldar158/OCCT_Meridian) to build FreeCAD Meridian. This branch preserves alternative and unfinished implementations as source diffs. Each row is a separate snapshot. Start from the matching clean upstream OCCT checkout and run `git apply --check /path/to/file.patch` before applying that one patch. The snapshots overlap.

| Source patch | Upstream base | Original local revision |
|---|---|---|
| [development/fix-chamfer-cylinder-period](development/fix-chamfer-cylinder-period.patch) | 89ed87794f | 7bec2d7521 |
| [development/fix-chamfer-disconnected-wall](development/fix-chamfer-disconnected-wall.patch) | 89ed87794f | 2c14cf082e |
| [development/fix-chamfer-end-corner](development/fix-chamfer-end-corner.patch) | 89ed87794f | be14448962 |
| [development/fix-chamfer-offset-corner](development/fix-chamfer-offset-corner.patch) | 89ed87794f | f1ab50b026 |
| [development/fix-chamfer-tangent-corner](development/fix-chamfer-tangent-corner.patch) | 89ed87794f | 097e00149b |
| [development/fix-fillet-side-vertex](development/fix-fillet-side-vertex.patch) | 89ed87794f | 7f2f20c989 |
| [development/meridian](development/meridian.patch) | 89ed87794f | afffa8cf78 |
| [development/perf-fillet-chamfer-tangency](development/perf-fillet-chamfer-tangency.patch) | 89ed87794f | 6f91b570d8 |
| [development/chamfer-tangent-submitted](development/chamfer-tangent-submitted.patch) | 89ed87794f | 4bbcadea38 |
| [development/chamfer-tangent-working](development/chamfer-tangent-working.patch) | 89ed87794f | 097e00149b + local edits |
| [development/fillet-missing-boundary](development/fillet-missing-boundary.patch) | 1575cce2cd | 42a8fa1b31 |
| [8.0.1/tangency-working](8.0.1/tangency-working.patch) | b8f597c677 | b8f597c677 + local edits |
| [8.0.1/boolean-hotspots](8.0.1/boolean-hotspots.patch) | b8f597c677 | df60b2318d |
| [8.0.1/boolean-interference-index](8.0.1/boolean-interference-index.patch) | b8f597c677 | 9714f9ead0 |
| [8.0.1/boolean-operation-costs](8.0.1/boolean-operation-costs.patch) | b8f597c677 | 69e5fe2167 |
| [8.0.1/boolean-prismatic-cut](8.0.1/boolean-prismatic-cut.patch) | b8f597c677 | f3b98caaad |
| [8.0.1/boolean-real-workloads](8.0.1/boolean-real-workloads.patch) | b8f597c677 | 3cb99cbcc9 |
| [8.0.1/operation-scout-screened](8.0.1/operation-scout-screened.patch) | b8f597c677 | 59a31565d4 |
| [8.0.1/real-operation-scout](8.0.1/real-operation-scout.patch) | b8f597c677 | 80c5a22afd |

## Upstream revisions

- [8.0.1](https://github.com/Open-Cascade-SAS/OCCT/commit/b8f597c677811d1f9f4d8a97f5ae2825c0353a42)
- [Development series](https://github.com/Open-Cascade-SAS/OCCT/commit/89ed87794fbbb6c065b3e905a2f4323cc73bd9b7)
- [Missing boundary curve work](https://github.com/Open-Cascade-SAS/OCCT/commit/1575cce2cdb1167f3a453d47a76d911d12df039e)

The snapshots above were checked by applying them to their bases and comparing the resulting production files with the originals. The separate [prototypes](prototypes) directory holds earlier source changes for which the exact starting tree can vary. Some are partial edits. Check compatibility before use. Test suites, test inputs, reports and binaries are omitted.

OCCT is distributed under [LGPL 2.1](LICENSE_LGPL_21.txt) with the [Open CASCADE exception](OCCT_LGPL_EXCEPTION.txt). The changes and archive preparation used AI assistance.
