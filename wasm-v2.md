- base on libbpf and wamr
- 400 行不到的代码（运行时）
- 内核态和 wasm 之间无序列化，共享内存（无内存拷贝）的双向通信，极大地提高了性能
- 可以访问几乎所有的 eBPF 底层 map 类型
- 可以通过 bpftool（我们修改过的版本）自动生成用户态 c skel


