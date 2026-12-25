# Hi, I’m Freya

I’m interested in **AI research and software engineering**. My projects range from building a testbed for AI agents to benchmarking parallel code on CPUs and GPUs.

I earned my BSc in Software Development at the IT University of Copenhagen, where I’m now pursuing an MSc in Computer Science.

## [Equal Terms](https://github.com/freyfromearth/equal-terms)

**Can a team of AI agents make better forecasts than one agent on the same budget?**

Equal Terms is my independent research project. I design the experiments and work with coding agents to build the platform using Python, Django and PostgreSQL. The full application is private, and current tests run offline on synthetic data.

A team can look more accurate by skipping hard questions. I plan to measure both forecast accuracy and the share of questions each side answers by the deadline.

> [Two requests swapped places after a restart](https://github.com/freyfromearth/equal-terms/blob/main/case-study.md) because the checkpoint writer sorted JSON keys. The queue is now stored as a list, and a regression test compares resumed runs with uninterrupted ones.

## Applied machine learning

**Decoding EEG signals** · Python, MNE, scikit-learn\
For my bachelor’s project, I reanalyzed EEG recordings from an uncanny valley study. I used logistic regression to test whether brain activity at each time point could predict which of three levels of facial realism a participant saw.

## Parallel computing

**[GPU partitioning](https://github.com/freyfromearth/gpu-partitioning)** · C++ and CUDA\
When does a GPU beat a single CPU thread? My [benchmark](https://github.com/freyfromearth/gpu-partitioning/blob/main/src/bench_partition.cu) times memory allocation, data transfers, CPU work and the GPU counting and scattering phases separately.

**[Multicore partitioning](https://github.com/freyfromearth/cmp-partitioning)** · C and pthreads\
I compare [per-thread buffers](https://github.com/freyfromearth/cmp-partitioning/blob/main/src/independent.c) with [shared buffers and atomic counters](https://github.com/freyfromearth/cmp-partitioning/blob/main/src/concurrent.c) to measure how thread count and CPU affinity affect throughput.

---

I’m open to software engineering, machine learning and research engineering roles.\
[freya.thomsen.dev@gmail.com](mailto:freya.thomsen.dev@gmail.com)
