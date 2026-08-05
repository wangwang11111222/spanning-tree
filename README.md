# Distributed Spanning Tree - Topology Definitions and Simulation Logs

This repository contains network topology definitions and simulation logs for a distributed spanning tree protocol similar to STP/RSTP. Each topology file defines a network graph as an adjacency list with simulation parameters, and each log shows the resulting spanning tree after convergence.

This public version focuses on topology design, convergence behavior, and output analysis.

## Distributed Protocol Flow

The simulator processes topologies using a distributed spanning tree algorithm:

1. Root election: switches elect the lowest-ID switch as root.
2. Path-cost propagation: each switch computes shortest path to root.
3. Port-role assignment: root ports and designated ports are selected.
4. Loop prevention: non-designated ports are blocked, producing a loop-free tree.

## Topologies

| Topology | Nodes | Loops | Description | TTL | Dropped Nodes |
|----------|-------|-------|-------------|-----|---------------|
| `Sample` | 3 | None | Linear chain: `1-2-3` | 2 | None |
| `NoLoopTopo` | 13 | None | Already a tree; verifies no disruption | 5 | 11 |
| `SimpleLoopTopo` | 4 | 1 | Square: `1-2-4-3-1` | 2 | None |
| `ComplexLoopTopo` | 13 | Multiple | 3x4 grid plus apex node 13 | 5 | 3, 7 |
| `TailTopo` | 7 | 1 | Loop with a tail | 5 | 2 |

## Repository Structure

```text
spanning-tree/
|-- src/                  # topology definitions
|-- logs/                 # converged tree outputs
|-- PROJECT_SUMMARY.md
`-- README.md
```

## Skills Shown

- Distributed systems reasoning.
- Network protocol convergence analysis.
- Graph topology design.
- Failure/drop behavior validation.
- Deterministic simulation-output review.
