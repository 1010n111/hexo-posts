---
title: 汇编、C/C++ 与 Rust 的性能边界，以及 Vibe Coding 写汇编的代价
date: 2026-12-17 09:50:00
categories: 技术笔记
tags:
  - 汇编
  - Rust
  - C++
  - 性能优化
  - Vibe Coding
author: ww
abbrlink: ba31411d
permalink: posts/assembly-vs-c-rust-vibe-coding/
---

汇编和 C/C++、Rust 谁更快，是性能讨论里的老问题。把它放到 Vibe Coding 的语境下，问题会变成两个：这些语言本身的上限在哪，以及让 AI 生成、人只负责验收时，哪种做法更划算。两件事值得分开说。

性能比较有一个容易忽略的前提：语言不直接决定速度，最终跑的是编译器或汇编器产出的机器码。手写汇编能完全控制寄存器、指令顺序和内存布局，理论上可以做到某个硬件上最快的版本；C/C++/Rust 则把寄存器分配、指令调度、循环展开、自动向量化这些工作交给编译器。GCC 的文档对 `-O1`、`-O2`、`-O3` 各档优化、循环向量化、profile-guided optimization 都有明确说明（[Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)）。换句话说，优化到位的编译器本来就在做手写汇编需要自己做的事，而且它对流水线和指令延迟的理解通常比普通开发者细。

这并不等于编译器永远赢。matklad 把优化器描述成按函数工作、擅长局部推理、但对跨函数内存布局帮助有限的工具；代码写法要让它看得出机会，自动向量化才会生效（[Can You Trust a Compiler to Optimize Your Code?](https://matklad.github.io/2023/04/09/can-you-trust-a-compiler-to-optimize-your-code.html)）。反过来，手写汇编也有测出优势的案例：有人用 C++ 和 x64 汇编分别实现快速排序，在 100 万项数组上汇编版本 92ms，三个编译器在 98–99ms，差距约 7%，作者自己的结论是编译器做得“够好”，为这点差距付出维护成本通常不划算（[Beating The Compiler](http://www.codersnotes.com/notes/beating-the-compiler/)）。Benchmarks Game 也提醒，最快的程序里有人写入了手写向量指令，但各语言投入的优化精力并不相同（[The Computer Language Benchmarks Game](https://benchmarksgame-team.pages.debian.net/benchmarksgame/which-programs-are-fastest.html)）。

所以常见的排名只在理想条件下成立：最优的手写汇编 ≥ 优化到位的 Rust/C/C++ ≥ 普通手写汇编（可能快也可能比编译器慢）≥ 未开优化的高级语言。其中“最优的手写汇编”和“普通手写汇编”的差距，往往比语言之间的差距大。

C 贴近硬件，几乎没有额外运行时开销，编译器成熟，长期是高性能底层的主力。C++ 用模板、内联等机制提供零成本抽象，写得好可以做到和 C 一样快；但隐式拷贝、虚函数调用、异常等特性如果使用不当，也可能引入开销。编译器能不能内联、能不能看穿指针间接，往往决定这些抽象是不是真的“零成本”。

Rust 的主打是内存安全，但不是靠运行时代价换的。Rust 官网的说法是没有运行时和垃圾回收器，借助所有权模型在编译期保证内存和线程安全（[Rust 官网](https://www.rust-lang.org/)）。release 构建打开优化后，性能通常对标 C/C++，多数业务和算法场景的差距很难感知。代价主要有两个：一是边界检查默认存在，Rust Performance Book 说明热循环里的边界检查影响通常比想象的小，而且通过迭代器、切片和断言可以让编译器消掉，实在不行才用 `get_unchecked`（[Bounds Checks](https://nnethercote.github.io/perf-book/bounds-checks.html)）；二是所有权模型需要时间熟悉，写高性能代码时还得知道哪些地方值得用 `unsafe`。Rust 的 `unsafe` 允许解引用裸指针、调用外部函数等五类操作，并不关闭借用检查，只是把检查责任交给开发者；和 C 代码互操作要通过 `extern "C"` 声明 ABI（[Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html)）。

落到选型上：

- 追求极限、标准库或编译器做不到的地方，比如 SIMD 精细调优、加密、信号处理、裸机中断，少量汇编嵌入 C 或 Rust 更合理，而不是整个项目用汇编。
- 传统高性能底层、操作系统、嵌入式，C/C++ 的生态和工具链仍然最成熟。
- 想要接近 C 的性能加内存安全，Rust 是当前比较平衡的选择。
- 绝大多数业务不需要手写汇编，编译器优化后的高级语言版本更稳、更划算。

Vibe Coding 这个词来自 Andrej Karpathy 2025 年 2 月的描述：完全顺着感觉走，把代码交给模型，接受 diff，遇到报错就把报错粘回去，代码逐渐超出自己的理解；他自己也说这适合周末丢弃式项目（[A quote from Andrej Karpathy](https://simonwillison.net/2025/feb/6/andrej-karpathy/)）。

把这套流程用在纯汇编上，别扭的地方集中在反馈链和平台绑定上。

C 和 Rust 的报错会告诉你类型、越界、借用问题；汇编里错一个寄存器、栈偏移或调用约定，多数时候只表现为程序崩溃或段错误。AI 很容易写出语法正确但栈不平衡、ABI 不兼容的代码，定位要靠 gdb、strace 和对 ABI 的理解，迭代速度远慢于高级语言。

平台绑定也很硬。Windows x64 默认使用四个寄存器传递整数参数（`RCX`、`RDX`、`R8`、`R9`），调用方还要预留 shadow store；Linux 侧遵循 System V AMD64 ABI，寄存器分配和栈规则是另一套（[x64 calling convention](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention?view=msvc-170)、[System V AMD64 ABI](https://gitlab.com/x86-psABIs/x86-64-ABI/-/wikis/uploads/fc4752d690a71a9a478cbcfd6b6ec0b9/x86-64-psABI-2020-10-07.pdf)）。系统调用号和调用约定也不同，x86-64 Linux 用 `write=1`、`exit=60`，调用号放 `rax`，参数放 `rdi`、`rsi`、`rdx` 等（[Linux Syscall Table](https://filippo.io/linux-syscall-table/)）。目标平台一换，寄存器和栈布局就要重调，而高级语言由编译器屏蔽这一层。

生态是另一个问题。文件读写、网络、GUI、JSON、加密，汇编没有开箱即用的库。AI 只能帮你封装系统调用或链接 C 库，写着写着就变成“汇编胶水调 C”，不再是纯汇编。优化收益也不可控：AI 生成的汇编通常以正确为先，未必比 GCC/Clang/rustc 开优化后的结果快；现代 CPU 的流水线、缓存和分支预测很复杂，手写序列经常不如编译器的调度结果。要证明它更快，得跑基准并看反汇编，不能只看“这是汇编”。

所以 Vibe + 汇编真正有价值的位置是局部嵌入：主程序仍然是 Rust/C/C++，把最热的一小段，比如 SIMD 循环、加密、校验、底层中断，用内联汇编或独立 `.s` 模块写。做法上可以限定目标平台，例如 Linux x86-64 直接走 syscall、不依赖 libc；每次只让 AI 完成极小任务，比如读标准输入或算一个校验和；要求同时给出语法（NASM/GAS）、编译运行命令和预期输出；用 strace、gdb 辅助排错；自己保留 ABI、栈对齐和系统调用号的基本知识，并接受它多半只能停在玩具和 demo 规模。

对比其他语言在 Vibe Coding 下的表现：Rust 目前是比较舒服的高性能选择，AI 容易写出可编译代码，工具链成熟，Miri 还能检查部分未定义行为（[Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html)），release 性能接近 C；C/C++ AI 也很熟，但容易生成野指针、越界访问，后期调试成本高；纯汇编虽然能生成，但需求一改，寄存器分配和栈布局都要重排，调试和迭代成本会迅速放大。

一句话取舍：Vibe Coding 优先追求快速交付、可迭代、易调试，纯汇编不适合作为默认选项；想玩底层、学 ABI 或抠一小段极致性能，就把汇编嵌在主语言里，只让 AI 碰那一小块。

## 参考

- [Optimize Options (Using the GNU Compiler Collection (GCC))](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)
- [Can You Trust a Compiler to Optimize Your Code?](https://matklad.github.io/2023/04/09/can-you-trust-a-compiler-to-optimize-your-code.html)
- [Beating The Compiler](http://www.codersnotes.com/notes/beating-the-compiler/)
- [The Computer Language Benchmarks Game](https://benchmarksgame-team.pages.debian.net/benchmarksgame/which-programs-are-fastest.html)
- [Rust Programming Language](https://www.rust-lang.org/)
- [Bounds Checks - The Rust Performance Book](https://nnethercote.github.io/perf-book/bounds-checks.html)
- [Unsafe Rust - The Rust Programming Language](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html)
- [A quote from Andrej Karpathy](https://simonwillison.net/2025/feb/6/andrej-karpathy/)
- [x64 calling convention](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention?view=msvc-170)
- [System V Application Binary Interface AMD64 Architecture Processor Supplement](https://gitlab.com/x86-psABIs/x86-64-ABI/-/wikis/uploads/fc4752d690a71a9a478cbcfd6b6ec0b9/x86-64-psABI-2020-10-07.pdf)
- [Searchable Linux Syscall Table](https://filippo.io/linux-syscall-table/)
