# Spanning Tree - Topology Fixtures and Converged Output Logs

An archive of **network topology fixtures** and the **converged spanning-tree output
logs** that were produced from them by a distributed spanning-tree simulator.

> **This repository is an archive of inputs and outputs, not a runnable project.**
> The simulator that consumed the fixtures in `src/` and produced the logs in
> `logs/` is **not included here**. The results in `logs/` therefore **cannot be
> regenerated from this repository alone.** See [Notes](#notes).

## Overview

The repository holds two matched sets of files:

- **`src/*.py`** - five topology fixtures. Each is a plain Python module that
  declares three module-level names and nothing else: no functions, no classes, no
  algorithm, no `main`. An ASCII diagram of the graph appears in a comment header.
- **`logs/*.log`** - one converged output log per fixture, recording the loop-free
  tree that the simulator settled on.

Each fixture defines exactly:

| Name | Type | Meaning |
|---|---|---|
| `topo` | `dict[int, list[int]]` | Undirected adjacency list keyed by switch ID. |
| `ttl_limit` | `int` | Hop/TTL bound supplied to the simulator. |
| `drops` | `list[int]` | Switch IDs to be removed before or during the run. |

Switches listed in `drops` do not appear in the corresponding log, and the
remaining switches form a connected, loop-free tree over the surviving graph.

## Features

- Five topology fixtures spanning the interesting cases: a trivial chain, a graph
  that is already a tree, a single four-node cycle, a densely looped grid, and a
  cycle with a pendant tail.
- Fixtures exercise **node-drop behaviour** - three of the five remove one or more
  switches, so the surviving graph differs from the declared graph.
- Fixtures are **pure data with zero imports**, so they can be loaded by any
  simulator or test harness without pulling in dependencies.
- Matched converged logs for every fixture, in a single stable text format.
- Non-contiguous switch IDs in `TailTopo` (IDs 1, 2, 3, 5, 7, 9, 11), so consumers
  cannot assume IDs are dense or zero-based.

## Directory Structure

```text
spanning-tree/
|-- src/                        # Topology fixtures (data only)
|   |-- Sample.py               # 3 nodes, chain 1-2-3, ttl_limit=2, drops=[]
|   |-- SimpleLoopTopo.py       # 4 nodes, single square loop, ttl_limit=2, drops=[]
|   |-- NoLoopTopo.py           # 13 nodes, already a tree, ttl_limit=5, drops=[11]
|   |-- ComplexLoopTopo.py      # 13 nodes, 3x4 grid + apex node 13, ttl_limit=5, drops=[3, 7]
|   `-- TailTopo.py             # 7 nodes, loop with a tail, ttl_limit=5, drops=[2]
|-- logs/                       # Converged spanning-tree output, one per fixture
|   |-- Sample.log
|   |-- SimpleLoopTopo.log
|   |-- NoLoopTopo.log
|   |-- ComplexLoopTopo.log
|   `-- TailTopo.log
|-- PROJECT_SUMMARY.md
|-- LICENSE
`-- README.md
```

### Fixture summary

| Fixture | Declared nodes | Loops | Shape | `ttl_limit` | `drops` | Nodes in log | Edges in log |
|---|---|---|---|---|---|---|---|
| `Sample` | 3 | none | chain `1-2-3` | 2 | none | 3 | 2 |
| `SimpleLoopTopo` | 4 | 1 | square `1-2-4-3-1` | 2 | none | 4 | 3 |
| `NoLoopTopo` | 13 | none | already a tree | 5 | `11` | 12 | 11 |
| `ComplexLoopTopo` | 13 | many | 3x4 grid plus apex node 13 | 5 | `3`, `7` | 11 | 10 |
| `TailTopo` | 7 | 1 | 4-cycle with a pendant tail | 5 | `2` | 6 | 5 |

In every log the surviving switches satisfy `edges = nodes - 1` and form a single
connected component, which is consistent with a spanning tree over the surviving
graph. That is an observation about the archived files, not a claim about the
simulator's correctness in general.

## Log Format

Each log has one line per surviving switch. A line lists that switch followed by
its neighbours in the converged tree, one `-` pair per neighbour, comma-separated:

```text
<switch> - <neighbour>[, <switch> - <neighbour>]...
```

For example, `logs/Sample.log`:

```text
1 - 2
2 - 1, 2 - 3
3 - 2
```

This describes the tree `1 - 2 - 3`: switch 1 keeps one link (to 2), switch 2 keeps
two (to 1 and 3), and switch 3 keeps one (to 2).

Conventions observed across the archived logs:

- Lines are ordered by ascending switch ID, and neighbours within a line are also
  ascending.
- Switches listed in the fixture's `drops` are absent entirely; they get no line.
- Links removed to break a loop are simply not listed.
- Adjacency is normally reported from both endpoints - if `a` lists `b`, then `b`
  lists `a`. There is one documented exception, below.

## Installation

No installation, build step, or dependency is required - the repository contains
only Python data modules and text logs.

```bash
git clone https://github.com/wangwang11111222/spanning-tree.git
cd spanning-tree
```

Reading a fixture requires nothing beyond a Python 3 interpreter.

## Usage

**There is nothing to execute in this repository.** The fixtures declare data and
the logs are static text. Typical uses are inspection and reuse.

Load a fixture:

```python
import sys
sys.path.insert(0, "src")

import ComplexLoopTopo as t

print(t.topo)        # {1: [2, 5], 2: [1, 3, 6], ...}
print(t.ttl_limit)   # 5
print(t.drops)       # [3, 7]
```

Parse a log into an adjacency map:

```python
def load_log(path):
    tree = {}
    with open(path) as fh:
        for line in fh:
            line = line.strip()
            if not line:
                continue
            for pair in line.split(","):
                a, b = (int(x) for x in pair.split("-"))
                tree.setdefault(a, []).append(b)
    return tree

print(load_log("logs/ComplexLoopTopo.log"))
```

To actually reproduce the logs you must supply your own simulator. It needs to read
`topo`, `ttl_limit`, and `drops` from a fixture, converge on a spanning tree, and
emit the format described above. Nothing in this repository does that.

## Dependencies

- Python 3 - only to import the fixtures. There are no third-party dependencies, no
  `requirements.txt`, and no standard-library imports in any fixture.

## Notes

- **The simulator is not part of this repository.** `src/` and `logs/` are inputs
  and outputs; the program that connected them is absent. The archived results
  cannot be regenerated here, and this README makes no claim about the algorithm
  the simulator used beyond what the files themselves show.
- **Known asymmetry in `logs/ComplexLoopTopo.log`.** Node `4` lists node `8`
  (`4 - 8`), but node `8`'s line is only `8 - 12` and does not list `4` in return.
  Every other adjacency in every other log is reported from both endpoints. The
  edge count still matches a spanning tree over the 11 surviving switches, so this
  looks like a reporting artifact in the log rather than a missing link - but since
  the simulator is unavailable, that cannot be confirmed. The log is archived
  unmodified.
- `NoLoopTopo` is already a tree before the run; it exists to check that a
  converging simulator leaves a loop-free graph intact rather than pruning it.
- `drops` semantics are inferred from the archived output: dropped switches are
  absent from the logs. Whether the simulator removed them up front or failed them
  mid-run is not determinable from these files alone.
- `TailTopo` declares 7 switches with non-contiguous IDs and drops node `2`, which
  is one of the four nodes forming its cycle, so the surviving graph is already
  loop-free before any link is blocked.
- No timing data, message traces, convergence-round counts, or performance results
  are included, and none should be inferred from this README.

## License

Released under the [MIT License](LICENSE).
