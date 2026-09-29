# Anant Gupta

I'm a computer science student at Cornell who builds systems at the hardware-software boundary. I currently lead autonomy development for Cornell Mars Rover and work on CPU/GPU execution with the [Capra Lab](https://capra.cs.cornell.edu/). Previously, I shipped embedded Linux and edge-ML work at Device.io for a 3,000-device production run.

[Portfolio](https://agupt0318.netlify.app/) | [LinkedIn](https://linkedin.com/in/anant0/)

## Selected work

- **[arm64-kernel](https://github.com/agupt0318/arm64-kernel)**: a bare-metal ARM64 operating system in C and assembly with virtual memory, EL0 processes, syscalls, a preemptive scheduler, a shell, and four-core bring-up across QEMU's `virt` and `raspi3b` targets.
- **[wirebus](https://github.com/agupt0318/wirebus)**: a C++23 TCP publish/subscribe broker with wait-free SPSC queues, topic-sharded workers, an 84 us p99 end-to-end latency, and sanitizer-backed delivery tests.
- **[flash-attention-cuda](https://github.com/agupt0318/flash-attention-cuda)**: FlashAttention implemented from scratch in CUDA, using about 32x less memory and running 1.7x faster than standard attention on a T4 at sequence length 4096.
- **[slangtoy](https://github.com/agupt0318/slangtoy)**: a browser playground for Slang shaders with WebGPU rendering and a 17 KB fallback compiler verified pixel-for-pixel against the official 9.7 MB compiler.
- **[RC-8](https://github.com/agupt0318/rc8)**: a deterministic fantasy console with a C virtual machine, a Rust compiler, a custom bytecode ISA, and a browser port tested frame-for-frame against the native runtime.
- **[LattPath](https://github.com/agupt0318/LattPath)**: a C++17 state-lattice planner with heading-aware motion primitives, OpenStreetMap inputs, and browser visualizations for single- and multi-agent routes.

## Current work

- Owning mission, perception, navigation safety, and testing for the Cornell Mars Rover autonomy subsystem.
- Building explicit CPU/GPU dependency handoffs for VDCores on NVIDIA GH200 systems with the Capra Lab.
- Contributing `ros2_control` work for omnidirectional drones with Cornell's [GeoDesiC Lab](https://geodesic.mae.cornell.edu/).
- Studying compositional instruction grounding in vision-language-action models in **[Where Does Language Die?](https://github.com/agupt0318/vla-where-does-language-die)**.

## Tools

C, C++, Python, Go, TypeScript, Rust, CUDA, and ARM64 assembly. I work mostly on operating systems, embedded Linux, GPU systems, robotics autonomy, networking, and developer infrastructure.
