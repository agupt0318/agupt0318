# Anant Gupta

Hi, I'm Anant. I'm a CS and ECE student at Cornell, and I like building systems that connect code to the physical world, from bare-metal operating systems and GPU kernels to robotics planners and perception pipelines. I care most about the projects where the engineering constraints are real: memory that has to be exact, hardware that has to boot, latency that has to hold.

I'm looking for software and systems internships across systems programming, ML infrastructure, robotics, and embedded.

## what i've been building

**[arm64-kernel](https://github.com/agupt0318/arm64-kernel)**
A bare-metal ARM64 operating system I wrote from scratch in C and assembly, with no libc and no vendor SDK. It boots on QEMU and the Raspberry Pi 3 and takes itself all the way to user mode: virtual memory, a preemptive scheduler, syscalls, and a shell that runs its own programs at EL0. Nineteen milestones, each one proven before I moved to the next.

**[flash-attention-cuda](https://github.com/agupt0318/flash-attention-cuda)**
The FlashAttention algorithm built from scratch as a fp32 CUDA kernel, tiled through on-chip SRAM so the N×N score matrix never touches HBM. I validated the math on CPU first, then on a Colab T4: exact to about 1e-7, 1.75× faster than naive attention at N=4096 while using 32× less memory. It ships with a Triton version and a one-click Colab notebook.

**[LattPath](https://github.com/agupt0318/LattPath)**
A C++17 state-lattice path planner for driving, with heading-aware motion primitives, an OpenStreetMap city builder, and browser visualizers. On the dense benchmark it expands far fewer states than A* and Dijkstra, and a cooperative multi-agent mode clears a Midtown Manhattan slice with zero execution-time conflicts.

**[DepthPerceptionZed](https://github.com/agupt0318/DepthPerceptionZed)**
Python tooling for ZED stereo depth and point-cloud capture on Jetson, with a macOS OpenCV fallback for development and a headless mode for streaming over SSH.

**[project_tracker](https://github.com/agupt0318/project_tracker)**
A React, Vite, and Supabase app I built to keep my own engineering momentum: daily check-ins, experiment logs, streaks, and progress analytics.

## what i work with

C, C++, CUDA, Python, and TypeScript/React. Bare-metal and systems programming, GPU kernels, robotics and motion planning, computer vision, and full-stack tooling. I also keep a [competitive-programming](https://github.com/agupt0318/competitive-programming) repo for algorithms practice.

## background

I'm studying computer science and electrical and computer engineering at Cornell. The through-line in what I build is the hardware-software boundary: getting real silicon, real GPUs, and real vehicles to do something correct and fast.
