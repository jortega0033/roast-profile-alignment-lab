# Roast Profile Alignment Lab

Phase 1 of [the program](https://github.com/jortega0033/roast-profile-alignment-lab/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Compare two runs that drift in time | Find a least-cost alignment under repeat limits | The delayed sample adds exactly one |
| Keep logged events lined up | Force declared pairs without losing path rules | A reversed anchor pair reports its keys |
| Share where the curves diverged | Save and export the match steps with the original traces | The reopened path agrees with the export |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses two entered traces of up to 600 samples each, whole tenths for readings, 12 ordered anchor pairs and repeat caps up to four. It compares records.

### Core method

1. Normalize each trace by strictly increasing sample time and stable event ID. The path starts and ends at the two endpoint pairs and must visit all user-paired anchors in increasing order. An index band limits permitted displacement from the configured alignment diagonal.
2. Use dynamic programming over pairs of sample indices and the prior step kind and repeat count. Allowed steps advance both indices or exactly one. Add squared reading difference and a stated penalty for a single-index step. Carry the repeat state across each forced anchor. Use stable step order to break exact ties.
3. Reconstruct the path and verify every step, anchor, repeat, band and summed cost independently. Compare with direct enumeration of monotone paths for small traces.

### Data contracts

- Trace contains elapsed input times, integer reading values and optional stable event keys. Case has paired anchors, band and repeat limit.
- Alignment contains ordered indexed pairs, cost and named anchor matches with source revision.

### Local workflow and failure boundaries

Open the delayed trace pair, inspect the extra matched sample and export the checked alignment. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Left [10,12,14], right [10,10,12,14], start and end paired, insertion penalty one and repeat cap one. The exact best cost is one, with pairs (0,0), (0,1), (1,2), (2,3).
2. Two anchor pairs with reversed order in one trace are invalid. Return the anchor keys.
3. With left length two and right length four, a forced pair (0,2) requires two consecutive single-index steps before the pair. A repeat cap of one makes this fixture infeasible.

Match exact cost and feasibility on 260 exhaustively checked trace pairs. The delayed-reading example costs one.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/roast-profile-alignment-lab/issues/1) lists the finish line. Estimated effort is 87 engineer hours.

1. Match exact cost and feasibility on 260 exhaustively checked trace pairs. The delayed-reading example costs one.
2. Verify every returned path for repeat, band and anchor constraints, including the state at a forced pair.
3. In offline Chrome, open both traces, inspect the extra matched sample, save and reopen the alignment and export its exact path.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 RA-01 Define recorded samples and named anchors | The current scaffold | 13 |
| 2 | #3 RA-02 Define path steps and exact costs | #2 RA-01 | 14 |
| 3 | #4 RA-03 Compute and verify a minimum path | #3 RA-02 | 18 |
| 4 | #5 RA-04 Compare a separate small path search | #2 RA-01 | 16 |
| 5 | #6 RA-05 Build trace and match-path review | #4 RA-03 | 13 |
| 6 | #7 RA-06 Connect offline path replay and export | #5 RA-04, #6 RA-05 | 13 |

Freeze inputs in RA-01. The engine follows RA-02 and RA-03. Reference work in RA-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
