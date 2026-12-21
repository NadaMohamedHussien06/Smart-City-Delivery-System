# Smart City Delivery System

A console-based C++ application for optimizing delivery operations across a city using algorithms from SCS315 – Algorithms Analysis & Design.

## Project Overview

The system models a delivery network containing locations, roads, delivery tasks, and truck orders.

## Modules

### 1. Shortest Path Optimization
- Dijkstra's algorithm for shortest paths from a selected warehouse.
- Floyd–Warshall for shortest paths between all pairs of locations.
- Distance display and path reconstruction.

### 2. Minimum-Cost Infrastructure
- Minimum spanning tree algorithm (Kruskal or Prim).
- Displays selected edges and total installation cost.
- Detects disconnected networks.

### 3. Task Scheduling
- Topological sorting for task dependencies.
- Cycle detection when no valid execution order exists.

### 4. Truck Loading Optimization
- 0/1 Knapsack using Dynamic Programming.
- Maximizes total profit within the truck's weight capacity.
- Displays selected orders, total weight, and maximum profit.

## Technologies
- C++
- Standard Template Library (STL)
- C++11 or later

## Getting Started

### Prerequisites
A C++11-compatible compiler such as GCC, or an IDE such as Code::Blocks.

### Compile
If all source files are in the same directory:

```bash
g++ -std=c++11 *.cpp -o SmartCityDelivery
```

### Run

Windows:
```bash
SmartCityDelivery.exe
```

Linux/macOS:
```bash
./SmartCityDelivery
```

Adjust the commands according to your actual project structure and executable name.

## Testing
Important edge cases include:
- Unreachable destinations.
- Disconnected networks.
- Circular task dependencies.
- Truck capacity too small for every order.

## Course
SCS315 – Algorithms Analysis & Design  
Academic Year: 2026–2027
