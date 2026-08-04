# Distributed Spanning Tree — Topology Definitions & Simulation Logs

This repository contains network topology definitions and simulation logs for a **distributed spanning tree protocol** (similar to STP/RSTP). Each topology file defines a network graph as an adjacency list along with simulation parameters, and the corresponding log shows the resulting spanning tree after convergence.

> **Note:** The core simulator engine is not included in this public repository due to course redistribution restrictions. This repo contains topology definitions, simulation parameters, and output logs.

## How the Topology Files Work

Each Python file in `src/` defines three variables consumed by the simulator:

```python
# Adjacency list: switch ID -> list of neighbor switch IDs
topo = { 1: [2, 3], 2: [1, 4], 3: [1, 4], 4: [2, 3] }

# Maximum TTL (time-to-live) for broadcast messages
ttl_limit = 2

# Switches to simulate as failed/disconnected (optional)
drops = []
```

The simulator processes these topologies using a distributed spanning tree algorithm:
1. **Root election** — switches elect the lowest-ID switch as root
2. **Path cost propagation** — each switch computes shortest path to root
3. **Port role assignment** — root ports and designated ports are selected
4. **Loop prevention** — non-designated ports are blocked, producing a loop-free tree

## Topologies

| Topology | Nodes | Loops | Description | TTL | Dropped Nodes |
|----------|-------|-------|-------------|-----|---------------|
| `Sample` | 3 | None | Linear chain: `1-2-3` | 2 | — |
| `NoLoopTopo` | 13 | None | Already a tree; verifies no disruption | 5 | 11 |
| `SimpleLoopTopo` | 4 | 1 | Square: `1-2-4-3-1` | 2 | — |
| `ComplexLoopTopo` | 13 | Multiple | 3×4 grid + apex node 13 | 5 | 3, 7 |
| `TailTopo` | 7 | 1 | Loop with a tail: `2-3-5-9-11-1` + `2-7-5` | 5 | 2 |

### Topology Diagrams

**Sample** — Linear chain:
```
1 --- 2 --- 3
```

**NoLoopTopo** — Already a spanning tree:
```
1 --- 2 --- 3 --- 4
|           |
5     6 --- 7 --- 8
|     |           |
9     10 -- 11    12
      |
      13
```

**SimpleLoopTopo** — Single square loop:
```
1 --- 2
|     |
3 --- 4
```

**ComplexLoopTopo** — Multi-loop grid with apex:
```
1 --- 2 --- 3 --- 4
|     |     |     |
5 --- 6 --- 7 --- 8
|     |     |     |
9 --- 10 -- 11 -- 12
      |     |
       \   /
        13
```

**TailTopo** — Loop with tail:
```
2 --- 7
|     |
3 --- 5 --- 9 --- 11 --- 1
```

## Log Format

Each log in `logs/` shows the active spanning tree edges after convergence:

```
1 - 2, 1 - 5
2 - 1, 2 - 6
...
```

Each line `X - Y, X - Z` lists the active links from switch `X`'s perspective. Blocked ports (loop-prevention) do not appear in the output.

## Repository Structure

```
spanning-tree/
├── src/
│   ├── Sample.py              # 3-node linear chain
│   ├── NoLoopTopo.py          # 13-node tree (no loops)
│   ├── SimpleLoopTopo.py      # 4-node square loop
│   ├── ComplexLoopTopo.py     # 13-node multi-loop grid + apex
│   └── TailTopo.py            # 7-node loop with tail
├── logs/
│   ├── Sample.log             # Converged tree: 1-2, 2-3
│   ├── NoLoopTopo.log         # Converged tree (unchanged from input)
│   ├── SimpleLoopTopo.log     # One port blocked to break the loop
│   ├── ComplexLoopTopo.log    # Multiple ports blocked; nodes 3 & 7 dropped
│   └── TailTopo.log           # Loop broken; node 2 dropped
├── .gitignore
├── PROJECT_SUMMARY.md
└── README.md
```

## Tech Stack

- **Language:** Python 3
- **Domain:** Distributed systems, network protocols (STP)
- **Concepts:** Root election, path cost propagation, loop prevention, port role assignment
