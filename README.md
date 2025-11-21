# 🌐 Computational Intelligence Lab 3: Adaptive Shortest Path Solver

## ✨ Project Overview

This project, developed for Computational Intelligence Lab 3, implements a comprehensive solution to the **Shortest Path Problem (SPP)** in weighted graphs. The core functionality lies in an intelligent `ShortestPathSolver` class that automatically selects the most suitable search algorithm based on the problem's characteristics: the presence of negative edge weights and available coordinate information (for heuristics).

The lab demonstrates the practical application and performance comparison of three fundamental graph search algorithms:

1.  **Dijkstra's Algorithm:** For graphs with non-negative edge weights.
2.  **A\* Search Algorithm:** An **informed search** using heuristics for faster performance on graphs with non-negative edge weights and spatial data.
3.  **Bellman-Ford Algorithm:** For graphs that may contain negative edge weights, with the crucial capability of **detecting negative cycles**.

---

## 💻 Code Structure and Detailed Explanation

The code is organized into three main functional blocks: utilities/data generation, the core solver class, and the experiment execution engine.

### I. Data Utilities and Setup

This section handles the initial configuration, data structures, and the creation of the graph problem itself.

#### 1. Setup and Helper Data Structures

| Component | Code Description | Rationale and Purpose |
| :--- | :--- | :--- |
| **`OUTPUT_DIR`** | `os.makedirs(OUTPUT_DIR, exist_ok=True)` | Creates a dedicated directory (`lab3_results`) to store all generated CSV logs, configurations, and visualizations, ensuring a clean workspace. |
| **`PriorityItem`** | `@dataclass(order=True)` class | This helper class is used with Python's **`heapq`** module (a min-heap). It stores the **priority** (the cumulative cost) and the actual **`node`** ID. The `order=True` setting ensures the heap sorts elements based on the priority, making it efficient for extracting the lowest-cost unvisited node in Dijkstra's and A\*. |

#### 2. Problem Generator (`create_problem_with_coords`)

This function is the **data factory** that creates the weighted graph problems used for testing.

* **Graph Model:** It generates $N$ nodes (specified by `size`) and assigns them random **(x, y) coordinates**.
* **Weight Calculation:** The base cost of an edge between nodes $A$ and $B$ is calculated using the **Euclidean distance** (straight-line distance) between their coordinates: $d = \sqrt{(x_A - x_B)^2 + (y_A - y_B)^2}$. This simulates real-world pathfinding where cost is related to physical distance.
* **Configuration Control:**
    * `density`: Randomly sets edges to $\text{np.inf}$ (no connection) based on the density, creating sparse or dense graphs.
    * `negative_values`: Introduces negative edge weights for specific test scenarios, forcing the use of the Bellman-Ford algorithm.

---

### II. The Core Solver Class (`ShortestPathSolver`)

This class encapsulates the graph logic and the three search algorithms.

#### 1. Initialization and Representation

The constructor is responsible for setting up the environment for the algorithms.

* **Cost Matrix Analysis:** It stores the input `cost_matrix` and immediately checks for negative values using `np.any(...)`. The `self.has_negative` flag is the primary decision variable for algorithm selection.
* **Adjacency List (`_build_adjacency_list`):** This private method converts the cost matrix (which is often slow for search) into an **adjacency list** (a dictionary mapping each node to a list of its `(neighbor, weight)` pairs). This format is the most efficient representation for graph traversal algorithms like Dijkstra's and A\*.
* **Heuristic Function (`_heuristic`):** The engine of A\* search. It calculates the **Euclidean distance** between the `node` and the `goal`. This function serves as the **estimated cost** from the current node to the target. It is an **admissible heuristic** because it never overestimates the true path cost, which guarantees A\* will find the optimal solution.

#### 2. Algorithm Implementations

### Dijkstra's Algorithm (`dijkstra`)

This classic algorithm finds the shortest path in graphs with **non-negative weights**.

* **Mechanism:** It uses a **priority queue (`heapq`)** to always extract the unvisited node with the lowest current path cost (`dist[u]`).
* **Relaxation:** For every neighbor $v$, it checks if the path through the current node $u$ is shorter: $d(u) + \text{weight}(u, v) < d(v)$. If so, it updates $d(v)$ and pushes the new path into the priority queue.
* **Output:** Returns the shortest path (as a list of node IDs) and the total cost.



### A\* Search Algorithm (`a_star`)

A\* is an **informed, goal-directed search** algorithm that improves upon Dijkstra's using a heuristic. Like Dijkstra's, it requires **non-negative weights**.

* **Cost Function:** It prioritizes nodes based on the **$f$-score**, which is the sum of two components:
    1.  **$g$-score:** The actual cost from the starting node to the current node (same as Dijkstra's distance).
    2.  **$h$-score (Heuristic):** The estimated cost from the current node to the target (calculated by `_heuristic`).
    * $$f(n) = g(n) + h(n)$$
* **Efficiency:** By focusing its search on areas that appear promising (low $h$-score), A\* significantly reduces the number of nodes it needs to explore compared to Dijkstra's.

### Bellman-Ford Algorithm (`bellman_ford`)

This algorithm is essential for graphs that may contain **negative edge weights**.

* **Mechanism:** It relaxes *all* edges repeatedly across the entire graph. The shortest path in a graph of $N$ nodes can have at most $N-1$ edges, so the main loop runs $N-1$ times.
* **Negative Cycle Detection:** A crucial feature. If after $N-1$ passes, running one more pass (the $N$-th pass) still finds an edge that can be relaxed, it means there is a **negative cycle** accessible from the source. In this scenario, the shortest path is undefined (or $-\infty$), and the function returns `neg_cycle = True`.

#### 3. Algorithm Selector (`find_shortest_path`)

This is the control logic that determines which of the three implemented algorithms to use for a given pathfinding request:

| Graph Condition | Algorithm Chosen | Rationale |
| :--- | :--- | :--- |
| **Negative Edges Present** | **Bellman-Ford** | It is the only algorithm among the three capable of handling negative weights and detecting negative cycles. |
| **Positive Edges + Coordinates** | **A\* Search** | Coordinates allow the use of an effective heuristic, making A\* much faster and more efficient than Dijkstra's. |
| **Positive Edges Only (No Coords)** | **Dijkstra's** | The safe and correct choice when no negative weights are present and no heuristic is available. |

---

### III. Experiment Runner and Visualization

This section handles the setup of experiments, execution, and persistent logging/output.

#### 1. Experimentation (`run_experiments`)

* **Test Configurations:** Defines a list of dictionaries (`test_configs`) with varying parameters (e.g., small size/sparse, large size/dense, positive only, negative allowed). This systematic approach tests the solver's robustness across different problem types.
* **Testing Pairs:** Randomly selects a few distinct source and target pairs for each configuration to ensure meaningful pathfinding is attempted.
* **Logging:** Prints real-time updates to the console, showing the configuration details and the result (cost, status, and path) for each test pair.

#### 2. Logging and Data Output (`save_..._csv`)

These functions use the **`pandas`** library to ensure the experimental data is stored in a structured, reusable format.

* `save_problem_to_csv`: Saves the graph's structure (nodes and edges) and the configuration used for external analysis.
* `save_results_to_csv`: Compiles all pathfinding attempts into a single summary CSV file, logging the source, target, algorithm used, final cost, and status.

#### 3. Visualization (`plot_graph_with_path`)

This function uses **`matplotlib`** to generate a clear, illustrative image of the pathfinding result (only for smaller graphs, where visualization is practical).

* **Full Graph:** All existing edges are drawn in light gray.
* **Shortest Path Highlight:** The optimal path found is drawn with a thick **red line** (`linewidth=3`), clearly indicating the discovered route.
* **Key Nodes:** The **Source** node is marked with a **Green Square**, and the **Target** node is marked with an **Orange Star** for instant recognition.
* **Context:** The plot title includes critical metadata (Algorithm, Cost, Status, and Configuration) to make the image self-explanatory.

---

## ▶️ Execution Instructions

1.  **Dependencies:** Ensure you have all necessary Python libraries installed:
    ```bash
    pip install numpy pandas networkx matplotlib
    ```
2.  **Run:** Execute the script from your terminal:
    ```bash
    problem_creator.py
    ```
3.  **Output:** All results, including the summary CSV, configuration logs, and path visualizations, will be saved in the **`lab3_results`** folder.