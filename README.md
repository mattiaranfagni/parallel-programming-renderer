# Parallel Renderer Optimization with OpenMP

This repository contains the implementation developed for the **Midterm Assignment** of the **Parallel Programming** course within the Master's Degree in **Computer Engineering** at the **University of Florence (Università degli Studi di Firenze)**.

The project explores several **OpenMP-based parallelization techniques** applied to a simple renderer responsible for displaying and animating circles on screen. The main goal is to investigate how shared-memory parallel programming can improve rendering performance and computational efficiency while preserving correctness.

Different approaches are evaluated, including workload partitioning, scheduling strategies, synchronization methods, and optimization techniques aimed at reducing contention and improving scalability. The performance of each implementation is analyzed and compared against a sequential baseline to assess speedup, efficiency, and overhead.

This work provides a practical study of the application of OpenMP in computer graphics workloads, highlighting both the advantages and limitations of parallelization in rendering scenarios.

## Objectives

- Apply OpenMP directives to a computationally intensive renderer.
- Explore different parallelization strategies.
- Analyze thread scheduling and load balancing techniques.
- Measure speedup, scalability, and parallel efficiency.
- Evaluate synchronization overhead and contention issues.
- Compare parallel implementations with the sequential version.

## Technologies

- C/C++
- OpenMP
- GCC / Clang
- Linux

## Repository Structure

```text
.
├── src/          # Source code
├── data/         # Test scenes and assets
├── results/      # Performance measurements and benchmarks
└── README.md
```

## Author

**Mattia Ranfagni**

*M.Sc. in Computer Engineering*  
*Parallel Programming*  
*University of Florence (UniFi)*
