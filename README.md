# Operating-System
# Operating System - Coding Assignments (REC | 3 Feb)

A collection of C programs implementing core Operating System algorithms, covering CPU Scheduling, Memory Allocation, Page Replacement, and Deadlock Avoidance.

---

## 📋 Table of Contents

- [CPU Scheduling Algorithms](#cpu-scheduling-algorithms)
- [Memory Allocation Algorithms](#memory-allocation-algorithms)
- [Page Replacement Algorithms](#page-replacement-algorithms)
- [Deadlock Avoidance](#deadlock-avoidance)
- [Input/Output Format](#inputoutput-format)
- [How to Compile & Run](#how-to-compile--run)

---

## CPU Scheduling Algorithms

### 1. First-Come, First-Served (FCFS)
Implements the FCFS CPU Scheduling Algorithm. Processes are executed in the order they arrive.

**Input:** Number of processes, Arrival Time (AT) and Burst Time (BT) for each process.

**Output:** Completion Time (CT), Turnaround Time (TAT), Waiting Time (WT) for each process, and Average TAT and Average WT.

**Formulas:**
- `CT` = Time at which process finishes execution
- `TAT = CT - AT`
- `WT = TAT - BT`

---

### 2. Shortest Job First (SJF) — Non-Preemptive
Among all arrived processes, the one with the minimum Burst Time is executed first.

**Input:** Number of processes, AT and BT for each process.

**Output:** CT, TAT, WT for each process, Average TAT and Average WT.

---

### 3. Round Robin (RR)
Processes are given a fixed Time Quantum (TQ) of CPU time in rotation.

**Input:** Number of processes, Time Quantum, AT and BT for each process.

**Output:** Average Turnaround Time and Average Waiting Time.

---

### 4. Non-Preemptive Priority Scheduling
The process with the highest priority (lowest numerical value) among arrived processes is executed first.

**Input:** Number of processes, AT, BT, and Priority for each process.

**Output:** Average Turnaround Time and Average Waiting Time.

---

## Memory Allocation Algorithms

### 5. First Fit Memory Allocation
Searches memory blocks sequentially and allocates the **first** block that satisfies the process size requirement.

**Input:**
1. Number of memory blocks (m)
2. Sizes of each memory block
3. Number of processes (n)
4. Sizes of each process

**Output:** For each process — whether allocated or not; if allocated, process number, process size, block number, block size, and internal fragmentation (block size − process size).

---

### 6. Best Fit Memory Allocation
Searches all memory blocks and allocates the **smallest** sufficient block for each process to minimize wastage.

**Input:** Same as First Fit.

**Output:** For each process — block number, block size, and internal fragmentation; or "not allocated" if no suitable block exists.

---

## Page Replacement Algorithms

### 7. FIFO Page Replacement
Pages are replaced in the order they were loaded — the oldest page in the frame is replaced first.

**Input:**
1. Number of pages in the reference string (n)
2. Reference string (space-separated integers)
3. Number of available frames

**Output:** Total number of Page Faults and Page Hits.

**Sample Input:**
```
7
1 3 0 3 5 6 3
3
```

---

### 8. LRU Page Replacement
The page that was **least recently used** is replaced when a fault occurs and frames are full.

**Input:** Same format as FIFO.

**Output:** Frame status at each step, total Page Faults, and total Hits.

---

## Deadlock Avoidance

### 9. Banker's Algorithm
Determines whether the system is in a **Safe State** by computing the Need matrix and finding a safe sequence.

**Input:**
1. Number of processes (p)
2. Number of resource types (r)
3. Allocation matrix (p × r)
4. Maximum Demand matrix (p × r)
5. Available resources vector (r values)

**Output:** Safe/Unsafe state; if safe, the Safe Sequence is displayed; otherwise, a deadlock warning is shown.

**Key Formula:**
- `Need[i][j] = Max[i][j] - Alloc[i][j]`

---

## Input/Output Format

| Algorithm | Key Input | Key Output |
|-----------|-----------|------------|
| FCFS | n, AT[], BT[] | CT, TAT, WT, Avg TAT, Avg WT |
| SJF | n, AT[], BT[] | CT, TAT, WT, Avg TAT, Avg WT |
| Round Robin | n, TQ, AT[], BT[] | Avg TAT, Avg WT |
| Priority | n, AT[], BT[], PR[] | Avg TAT, Avg WT |
| First Fit | m, blocks[], n, processes[] | Allocation details, fragmentation |
| Best Fit | m, blocks[], n, processes[] | Allocation details, fragmentation |
| FIFO | n, ref[], frames | Page Faults, Hits |
| LRU | n, ref[], frames | Page Faults, Hits |
| Banker's | p, r, Alloc[][], Max[][], Avail[] | Safe/Unsafe, Safe Sequence |

---

## How to Compile & Run

All programs are written in **C (GCC 9.2.0)**.

```bash
# Compile
gcc -o program program.c

# Run
./program
```

Follow the prompts to enter the required inputs interactively.

---

## Platform

These assignments were completed on **FACEPrep** — Operating System Coding Module (REC | 3 Feb).  
All questions are marked as **Completed** ✅.
