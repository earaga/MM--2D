# Matrix Multiplication - 2D Parallel (MM-2D)

## 📌 Course

CS 5350 - Parallel and Distributed Algorithms

## 👨‍💻 Description

This project implements the **2D Parallel Matrix Multiplication (MM-2D)** using OpenMP.

The algorithm divides the available threads into a **√P × √P grid**, where each thread computes a sub-block of the result matrix.

---

## ⚙️ Algorithm Overview

* Input:

  * Matrix A (m × n)
  * Matrix B (n × q)

* Output:

  * Matrix C (m × q)

* Threads are organized into a 2D grid:

  √P × √P

* Each thread P(i,j):

  * Computes a submatrix of C
  * Handles a block of rows and columns

---

## 🚀 Compilation

```bash
gcc -fopenmp mm_2d.c -o mm_2d -lm
```

---

## ▶️ Execution

```bash
./mm_2d
```

---

## 📊 Performance Metrics

* Execution Time

* Speedup:

  Speedup = T_serial / T_parallel

* Cost:

  Cost = P × T_parallel

---

## ⚠️ Notes

* Number of threads P must be a **perfect square**
* Results are validated against serial implementation
* Tested on shared memory architecture using OpenMP

---

## 👥 Contribution

* Your Name: MM-2D Implementation
