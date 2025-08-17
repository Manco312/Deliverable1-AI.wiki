# Genetic Algorithm 🧬

## 📌 Problem Definition  

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a03a7bed-e11d-4771-a24f-c129a20c76d4" />

The chosen problem is the **optimization of a weekly workout routine**.  
The goal is to automatically generate a **7-day schedule** that balances training different muscle groups (Back, Chest, Legs, Arms) while ensuring sufficient rest days and avoiding overtraining.  

This is a **planning problem**, since it involves deciding *what to do each day of the week*.  

Using a **Genetic Algorithm (GA)** is suitable because the solution space is large and full of possible invalid or suboptimal routines. GAs are effective at searching through complex spaces and progressively improving solutions using evolutionary operators.

---

## 🧩 Representation (Chromosome)  
A potential solution (chromosome) is represented as a list of 7 integers, where each gene corresponds to the activity of one day:  

- `0` → Rest  
- `1` → Back  
- `2` → Chest  
- `3` → Legs  
- `4` → Arms  

**Example:**  

```
[0, 1, 2, 4, 3, 4, 0]
```

This corresponds to: Rest, Back, Chest, Arms, Legs, Arms, Rest.  

---

## 🏋️ Fitness Function  
The fitness function evaluates the quality of a weekly routine based on:  

- ✅ Having at least **1 rest day** (preferably 2).  
- ✅ Training **each muscle group at least once** (Back, Chest, Legs, Arms).  
- ✅ Avoiding **consecutive training of the same muscle group**.  
- ✅ Ensuring at least **2 days of Arms**.  

The score starts at 100 and penalties are applied when constraints are not satisfied.  

---

## 🔄 Genetic Algorithm Components  

- **Selection:** Tournament between two individuals, keeping the one with the higher fitness.  
- **Crossover:** Two-point crossover, exchanging segments between two parents.  
- **Mutation:** With some probability, two days in the routine are swapped.  
- **Stopping criterion:** The process runs for a fixed number of generations (e.g., 20), returning the best routine found.  

---

## 🏆 Results  

After several generations, the GA converges to valid and optimized routines.  

**Example Output:**  

```
Gen 1: [0, 1, 2, 3, 4, 0, 4] | Fitness: 90
Gen 2: [0, 1, 2, 4, 3, 4, 0] | Fitness: 100
Gen 3: [0, 1, 2, 4, 3, 4, 0] | Fitness: 100

Best solution found: [0, 1, 2, 4, 3, 4, 0]
Routine Summary:
Day 1: Rest
Day 2: Back
Day 3: Chest
Day 4: Arms
Day 5: Legs
Day 6: Arms
Day 7: Rest
```

The algorithm successfully generates a **balanced workout plan** that includes variety, prevents overtraining, and ensures recovery.  

---

## 📊 Analysis & Conclusions  

- The GA is effective for solving **planning problems** with multiple constraints and a large search space.  
- The representation of solutions as chromosomes allows easy application of crossover and mutation.  
- The fitness function is crucial for guiding the search towards **feasible and high-quality solutions**.  
- Although the algorithm does not guarantee a globally optimal solution, it consistently finds **practical and valid routines**.  