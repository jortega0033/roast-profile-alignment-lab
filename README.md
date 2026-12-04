# Roast Profile Alignment Lab

Small coffee roastery batch record comparison. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8857/ in Chrome.

    python -m roast_profile_alignment_lab serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline constrained time-series alignment engine with exact path costs and anchors. Extend it to event-aware templates, batch groups, missing samples and reproducible comparison reports.

**Score.** Count wrong optimal costs, infeasible results or invalid matched paths against an independent tiny-path enumeration. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Align two recorded roasts and show a verified match path. Match exact cost and feasibility on 260 exhaustively checked trace pairs. The delayed-reading example costs one. | 87 | [#1](https://github.com/jortega0033/roast-profile-alignment-lab/issues/1) |
| 2 | Multiple recorded signals. Fifty weighted-signal fixtures match independent costs. | 87 | [#9](https://github.com/jortega0033/roast-profile-alignment-lab/issues/9) |
| 3 | Missing samples. Seventy sparse traces reproduce expected matched paths. | 89 | [#10](https://github.com/jortega0033/roast-profile-alignment-lab/issues/10) |
| 4 | Template and batch groups. Forty grouped comparisons replay each alignment deterministically. | 91 | [#11](https://github.com/jortega0033/roast-profile-alignment-lab/issues/11) |
| 5 | Anchor suggestions. Sixty known event pairs match the recorded expected outcomes. | 86 | [#12](https://github.com/jortega0033/roast-profile-alignment-lab/issues/12) |
| 6 | Trace comparison bundles. Thirty offline reports rebuild every displayed alignment from pinned inputs. | 90 | [#13](https://github.com/jortega0033/roast-profile-alignment-lab/issues/13) |

Phase 1 is estimated at 87 engineer hours. The full program is estimated at 530 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/roast-profile-alignment-lab/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
