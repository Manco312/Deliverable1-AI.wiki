## 🤖 Search Agent  

### Problem Selection

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/1c3e38e1-15fc-4ed1-9d30-73b516f953a8" />

We chose the **Wolf, Sheep, and Cabbage river crossing puzzle**.  
The farmer must transport a wolf, a sheep, and a cabbage from the left bank to the right bank of a river. The boat can only carry the farmer and one item at a time.  

Constraints:  
- The wolf cannot be left alone with the sheep.  
- The sheep cannot be left alone with the cabbage.  

The objective is to move all elements safely to the opposite bank.  

---

### Algorithm Justification  
We implemented the **Breadth-First Search (BFS)** algorithm, as it is:  
- ✅ **Complete**: it always finds a solution if one exists.  
- ✅ **Optimal**: BFS guarantees the shortest sequence of moves.  
- ⚠️ **Memory complexity**: proportional to the number of states stored in the frontier (can grow quickly). The advantage in this case is that the problem doesn't require a lot of states to be solved.
- ⏱️ **Time complexity**: \(O(b^d)\), where *b* is the branching factor and *d* the depth of the solution.  

We compared BFS with **Depth-First Search (DFS)**:  
- DFS is **not always optimal** (may return longer or invalid solutions).  
- DFS consumes less memory but risks exploring dead ends or infinite paths.  

This comparison shows why BFS is more suitable for this problem.  

---

### 🟦 Breadth-First Search (BFS)  

**Breadth-First Search (BFS)** is an uninformed search algorithm that explores all nodes at the current depth level before moving on to the next level. It uses a **FIFO queue** (First-In, First-Out) to manage the frontier of nodes to be explored.  

#### How it works:  
1. Start with the initial state and place it in the frontier (queue).  
2. Repeatedly remove the first node from the queue.  
3. If it is the goal state, return the solution.  
4. Otherwise, generate all valid successor states and add them to the end of the queue.  
5. Continue until a solution is found or the frontier is empty.  

#### Why BFS for this problem?  
In the *Wolf, Sheep, and Cabbage* puzzle, BFS ensures the **shortest sequence of moves** to safely transport all elements across the river. It systematically explores possible states without getting stuck in invalid or looping states, making it the most reliable choice for this scenario.  

---

### State Space Definition  
- **States**: represented as a tuple `(wolf, sheep, cabbage, farmer)` where each element can be `'L'` (left bank) or `'R'` (right bank).  
- **Actions**:  
  - `move_farmer`  
  - `move_wolf` (farmer and wolf cross)  
  - `move_sheep` (farmer and sheep cross)  
  - `move_cabbage` (farmer and cabbage cross)  
- **Transition model (Result)**: each action updates the state if valid. Invalid states (wolf with sheep, or sheep with cabbage without farmer) are discarded.  
- **Action cost**: There are no costs, because it would always be the same for this problem.

---

### Results  
Our BFS agent produced the following:  
- ✅ **Solution found** (safe sequence of moves).  
- ⏱️ **Execution time**: measured in seconds.  
- 📊 **Nodes explored**: total number of states expanded.

```
Initial state: ('L', 'L', 'L', 'L')
Action: move_sheep, State: ('L', 'R', 'L', 'R')
Action: move_farmer, State: ('L', 'R', 'L', 'L')
Action: move_wolf, State: ('R', 'R', 'L', 'R')
Action: move_sheep, State: ('R', 'L', 'L', 'L')
Action: move_cabbage, State: ('R', 'L', 'R', 'R')
Action: move_farmer, State: ('R', 'L', 'R', 'L')
Action: move_sheep, State: ('R', 'R', 'R', 'R')
The farmer successfully transported all items to the other side!
Execution time: 0.000038 seconds
Number of explored nodes: 9
```

## 📊 Analysis and Conclusions  

### Analysis  
The implementation of the **Breadth-First Search (BFS)** algorithm for the *Wolf, Sheep, and Cabbage* problem allowed us to evaluate key aspects of uninformed search strategies:  

- **Completeness:** BFS always finds a solution when one exists. In our case, it successfully found the valid sequence of crossings that satisfies all constraints.  
- **Optimality:** Since each move has a uniform cost, BFS guarantees the solution with the **minimum number of moves**.  
- **Performance:** The algorithm explored a limited number of states due to the small problem space, with low execution time. However, in larger and more complex problems, BFS can become inefficient because of its exponential growth in memory and time requirements.  
- **Comparison with DFS:** Unlike BFS, Depth-First Search (DFS) may reach invalid states or explore longer paths. Although DFS requires less memory, it does not guarantee optimal solutions for this problem.  

### Conclusions  
1. BFS proved to be the most appropriate algorithm for the *Wolf, Sheep, and Cabbage* puzzle, ensuring both **solution completeness and optimality**.  
2. The experiment highlights the trade-off between **optimality and memory consumption**: BFS guarantees optimal paths but at the cost of higher memory usage.  
3. This problem illustrates how **state space representation and constraints** play a crucial role in AI problem-solving.  
4. Comparing BFS with DFS reinforces the importance of selecting the right algorithm depending on whether the priority is **optimal solutions** (BFS) or **memory efficiency** (DFS).  
5. The exercise provided valuable insights into how classical search algorithms can be applied to structured decision-making problems, setting the foundation for more advanced approaches such as heuristic search (e.g., A*).  
