# Hi, I’m Freya

I’m an MSc student in Computer Science at the IT University of Copenhagen. From CPU threads to AI agents, I’m interested in **when splitting the work is worth the cost of coordination**.

## Agent Hub

**Can a team of AI agents make better forecasts than one agent on the same budget?**

Agent Hub is my independent research project. I design the experiments and work with coding agents to build the platform in Python and PostgreSQL. The code is private, and the tests run offline on synthetic data.

A team can look more accurate simply by skipping hard questions. I plan to measure both forecast accuracy and the share of questions each side answers by the deadline.

> In a separate scheduling test, an early signal triggered an extra check that caught a critical event. With just one tick of delay, the signal arrived too late to change the schedule. The next check fell after the deadline.

## Parallel computing

**[GPU partitioning](https://github.com/freyfromearth/gpu-partitioning)** · C++ and CUDA\
When does a GPU beat a single CPU thread? My [benchmark](https://github.com/freyfromearth/gpu-partitioning/blob/main/src/bench_partition.cu) times memory allocation, transfers, CPU work and kernels separately.

**[Multicore partitioning](https://github.com/freyfromearth/cmp-partitioning)** · C and pthreads\
How does contention affect throughput? I compare [per-thread buffers](https://github.com/freyfromearth/cmp-partitioning/blob/main/src/independent.c) with [shared buffers and atomic counters](https://github.com/freyfromearth/cmp-partitioning/blob/main/src/concurrent.c) as I vary thread count and CPU affinity.

---

I’m open to research engineering and AI infrastructure roles.\
[freya.thomsen.dev@gmail.com](mailto:freya.thomsen.dev@gmail.com)
