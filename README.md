# Multiprocess Pipeline

A small C framework that chains functions together as separate processes connected by pipes, plus two example pipelines built on it.

## 🎓 About

CS2002 (Systems and Services) practical for week 11, University of St Andrews, 2021. Individual work. The task was to get experience with processes and simple inter-process communication in C. The specification is in [`W11-SP.pdf`](./W11-SP.pdf).

## 🔧 What it does

The API in `src/Pipeline.h` lets you build a pipeline out of stage functions of type `void f(int input, int output)`:

* `new_Pipeline()` creates an empty pipeline
* `Pipeline_add(p, f)` appends a stage (returns `false` if it cannot grow)
* `Pipeline_execute(p)` runs every stage in its own process, each stage's output pipe feeding the next stage's input
* `Pipeline_free(p)` releases the memory

Two example programs use it:

* **`SumSquaresPipeline`**: stages generate the integers 1..n, square them, then sum and print the total
* **`SievePipeline`**: a prime sieve. One stage generates 2..max, then each following stage takes the first number it receives as a prime, prints it and passes on only the numbers that are not multiples of it

`TestPipeline` is a small test program (adapted from the RPN calculator practical's `TestStack.c`) that checks the pipeline, including an interactive "double a number" pipeline.

## 🧠 How it works

* `Pipeline` stores an array of function pointers that is grown with `realloc` as stages are added.
* `Pipeline_execute` follows the specification's design: each iteration creates a pipe and forks. The parent runs stage `i` (reading the previous pipe, writing the new one) and waits for its child, while the child carries on to set up stage `i+1`. So the original process runs the first stage and each later stage runs in a descendant, which is why the printed parent IDs form a chain. The surplus child created at the last iteration exits immediately.
* The report also describes an alternative, where one parent forks every stage (`Pipeline_execute_alt`), which is not in the submitted source.
* Integers are written to the pipes as raw `int`s. The sieve marks the end of its stream with `-1`.

## 🚀 Run it

Needs `clang` (the Makefile's `CC`) and a POSIX system.

```bash
cd src
make
./SumSquaresPipeline < squares.in
./SievePipeline < sieve1.in
./TestPipeline
```

`squares.in` holds the count (`10`); `sieve1.in` holds the number of primes and the upper bound (`20 100`). `make clean` removes the binaries. Each stage prints its process and parent process IDs, so you will see the chain of processes.

The Makefile builds cleanly on macOS with clang, and both example programs run. Process IDs and the order of interleaved output vary from run to run.

## 📊 Results

Sample output from the report (`squares.in` containing `10`):

```
Setting up pipeline to calculate the sum of squares of integers 1 to 10.
generateInts: process 378320, parent 342925
squareInts: process 378321, parent 378320
sumIntsAndPrint: process 378322, parent 378321
sumIntsAndPrint: result = 385
```

Sieve of the first 5 primes up to 15:

```
Setting up pipeline to sieve out the first 5 prime numbers up to 15
generateInts: process 378264, parent 342925
sieveInts: process 378265, parent 378264: prime = 2
sieveInts: process 378266, parent 378265: prime = 3
sieveInts: process 378267, parent 378266: prime = 5
sieveInts: process 378268, parent 378267: prime = 7
sieveInts: process 378269, parent 378268: prime = 11
```

The three `TestPipeline` tests all passed (3 / 3). A run with a larger input:

![Sieve with a large number](./report/images/sieveInts.png)

## 📄 Report

[`report/report.pdf`](./report/report.pdf) covers the design, testing and conclusions. Its sources are `report/report.org` and `report/report.tex`.
