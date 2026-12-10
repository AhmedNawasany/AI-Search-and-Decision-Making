# AI Search and Intelligent Decision-Making

**Python | Classical AI | Optimisation | Instance-based learning**

A collection of undergraduate AI projects exploring route planning, adversarial reasoning, nearest-neighbour classification and autonomous decision-making under partial observability.

## 1. Graph search and stochastic optimisation

Implemented breadth-first search (BFS), uniform-cost search (UCS) and A* for grid-based route planning with obstacles and elevation-dependent movement costs. A* supports Manhattan and Euclidean distance heuristics. Debug output tracks visits, first and last visit order, and the discovered path.

A separate simulated-annealing implementation iteratively proposes local path adjustments, compares route costs and can accept worse candidates according to a cooling schedule. This explores the trade-off between local improvement and escaping local optima.

## 2. KD-tree and KD-forest classification

Implemented recursive multidimensional KD-trees for nearest-neighbour wine-quality classification using 11 input features. Nearest-neighbour search prunes branches using distance to the split boundary. The KD-forest builds multiple trees on independently sampled subsets of approximately 80% of the training data and combines predictions through majority voting.

## 3. Minimax and alpha-beta pruning

Implemented recursive MAX/MIN game-tree evaluation and alpha-beta bounds using JSON-configured trees. The pruning implementation also reports nodes excluded from active search, including a separate traversal of removed subtrees to calculate reporting values. No runtime speed-up is claimed because that reporting step can still visit those nodes.

| Validation | Result |
|---|---:|
| Minimax reference cases | 7/7 passed |
| Alpha-beta reference cases | 7/7 passed |

Both supplied test suites were rerun against the uploaded implementation during portfolio preparation. These results establish agreement with the supplied reference outputs, not general correctness on every possible tree.

## 4. Wumpus World intelligent agent

An agent explores an unknown cave using sensory feedback (stench, breeze, glimmer, bump and scream). It maintains internal state, infers hazard candidates, identifies safe cells, plans routes using BFS, and evaluates risky frontier cells when safe exploration is exhausted. Its objective is to collect gold and return safely to the exit.

```mermaid
flowchart TD
    A[Receive percepts] --> B[Update internal knowledge]
    B --> C[Infer hazards and safe cells]
    C --> D[Select objective and route]
    D --> E[Execute action]
    E --> A
```

**Academic result:** 10/10, recorded in the original project README; the grading result was not independently verified for this showcase.

## Skills demonstrated

| Area | Techniques |
|---|---|
| Search | BFS, UCS, A*, path reconstruction |
| Optimisation | Simulated annealing, stochastic local search |
| Learning | KD-tree, nearest-neighbour classification, ensemble voting |
| Adversarial AI | Minimax, alpha-beta bounds |
| Autonomous agents | Knowledge tracking, logical inference, risk-aware planning |
| Validation | Reference-output testing and debugging |

## Scope

This documentation-only showcase combines three original coursework repositories. The full source, datasets, test fixtures, maps and environment assets are not published pending permission. The graph-search, classification and Wumpus World implementations were inspected but not rerun for this showcase. Original course/starter-code and AI-assistance attribution should be retained where applicable.

**Ahmed Al-Nawasany** · Computer Science · Artificial Intelligence
