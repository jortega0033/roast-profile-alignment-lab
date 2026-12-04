# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `roast_profile_alignment_lab/server.py` | RA-01 | Loopback entry point and static resource allowlist. |
| `roast_profile_alignment_lab/traces.py` | RA-01 | Define recorded samples and named anchors. |
| `roast_profile_alignment_lab/lattice.py` | RA-02 | Define path steps and exact costs. |
| `roast_profile_alignment_lab/alignment.py` | RA-03 | Compute and verify a minimum path. |
| `roast_profile_alignment_lab/oracle.py` | RA-04 | Compare a separate small path search. |
| `roast_profile_alignment_lab/browser.py` | RA-05 | Build trace and match-path review. |
| `roast_profile_alignment_lab/verification.py` | RA-06 | Connect offline path replay and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
