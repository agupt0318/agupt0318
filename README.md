# Anant Gupta

I'm a computer science student at Cornell who builds systems at the hardware-software boundary. I lead autonomy development for Cornell Mars Rover and research CPU/GPU execution with the [Capra Lab](https://capra.cs.cornell.edu/). Previously, I shipped embedded Linux and edge-ML work at Device.io for a 3,000-device production run.

[Portfolio](https://agupt0318.netlify.app/) | [LinkedIn](https://linkedin.com/in/anant0/)

## Selected work

- **[arm64-kernel](https://github.com/agupt0318/arm64-kernel)**: a bare-metal ARM64 operating system in C and assembly with virtual memory, EL0 processes, syscalls, a preemptive scheduler, a shell, and four-core bring-up across QEMU's `virt` and `raspi3b` targets.
- **[wirebus](https://github.com/agupt0318/wirebus)**: a C++23 TCP publish/subscribe broker with wait-free SPSC queues, topic-sharded workers, an 84 us p99 end-to-end latency, and sanitizer-backed delivery tests.
- **[flash-attention-cuda](https://github.com/agupt0318/flash-attention-cuda)**: FlashAttention implemented from scratch in CUDA, using about 32x less memory and running 1.7x faster than standard attention on a T4 at sequence length 4096.
- **[slangtoy](https://github.com/agupt0318/slangtoy)**: a browser playground for Slang shaders with WebGPU rendering and a 17 KB fallback compiler verified pixel-for-pixel against the official 9.7 MB compiler.
- **[RC-8](https://github.com/agupt0318/rc8)**: a deterministic fantasy console with a C virtual machine, a Rust compiler, a custom bytecode ISA, and a browser port tested frame-for-frame against the native runtime.
- **[VLA grounding evaluation](https://github.com/agupt0318/vla-where-does-language-die)**: a 1,440-trial study of compositional grounding failures in SmolVLA, accepted as a poster at the [NeurIPS 2026 RoboPAD Workshop](https://openreview.net/forum?id=DPOBsubW55).

## Current work

- Owning mission, perception, navigation safety, and testing for Cornell Mars Rover; simplified the ROS 2 autonomy stack by about 8,000 net lines while preserving behavior through 116 tests.
- Building explicit CPU/GPU dependency handoffs for VDCores on NVIDIA GH200 systems; reduced median end-to-end latency by 15.97% across 1,000 iterations for a fixed GPU-CPU-GPU chain.
- Contributing `ros2_control` work for omnidirectional drones with Cornell's [GeoDesiC Lab](https://geodesic.mae.cornell.edu/).

## Tools

C, C++, Python, Go, TypeScript, Rust, CUDA, and ARM64 assembly. I work mostly on operating systems, embedded Linux, GPU systems, robotics autonomy, networking, and developer infrastructure.
