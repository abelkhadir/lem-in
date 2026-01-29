# lem-in

An ant colony pathfinding simulator written in Go. This project solves the "lem-in" problem: given a graph with a start room and end room, find optimal non-overlapping paths to route a specified number of ants from start to end in minimum time steps.

## Overview

The program reads an input file describing:
- Number of ants to move
- Rooms (with coordinates)
- Links between rooms
- A designated start room and end room

It then:
1. Finds all shortest paths from start to end
2. Selects the best set of non-overlapping paths
3. Distributes ants across paths
4. Simulates ant movement and outputs the result

## Usage

```bash
go run . <input_file>
```

Or build and run:
```bash
go build -o lem-in
./lem-in <input_file>
```

## Input Format

The input file must contain:
1. **Number of ants** (first line, positive integer)
2. **Rooms** (format: `name x y`)
   - Room names cannot start with 'L' or contain spaces
   - Coordinates must be unique
3. **Links** (format: `room1-room2`)
   - Defines connections between rooms
4. **Special directives**:
   - `##start` - marks the next room as the start room
   - `##end` - marks the next room as the end room

### Example Input

```
10
##start
start 0 0
##end
end 5 5
middle 2 2
start-middle
middle-end
```

## Project Structure

- [main.go](main.go) - Entry point and main logic
- [parser.go](parser.go) - Input file parsing and validation
- [distributor.go](distributor.go) - Ant distribution across paths
- [simulator.go](simulator.go) - Ant movement simulation and output
- [farm/](farm/) - Farm and Room data structures
- [pathfinder/](pathfinder/) - Pathfinding algorithms (BFS, path selection)

## Algorithms

### Pathfinding
- **FindAllShortestPaths**: BFS-based algorithm to find all shortest paths from start to end
- **SelectBestPaths**: Greedy selection of best non-overlapping paths based on path length
- **FindNonOverlappingPaths**: Alternative path selection ensuring no shared rooms (except start/end)

### Distribution
- Ants are distributed across available paths to minimize total movement time

### Simulation
- Ants move one step per turn along their assigned paths
- Output shows ant positions at each step

## Requirements

- Go 1.22+

## Building

```bash
go build -o lem-in
```

## Example

Given the input above with 10 ants, the program would:
1. Find paths from `start` to `end`
2. Select optimal paths (e.g., `start → middle → end`)
3. Distribute 10 ants across available paths
4. Output the movement simulation
