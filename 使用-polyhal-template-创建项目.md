## 安装 cargo-generate

```shell
cargo install cargo-generate
```

## 创建项目 p1

```shell
cargo generate --git https://github.com/Byte-OS/polyhal-template.git -n p1
```

## 安装 cargo-binutils 和 qemu-system-(x86_64, aarch64, riscv64, loongarch64)

```shell
cargo install cargo-binutils
# 如果是 archlinux 那么直接安装
sudo pacman -S qemu-system-riscv qemu-system-aarch64 qemu-system-x86 qemu-system-loongarch64
# 如果是 fedora 那么使用下面的指令进行安装
sudo dnf install qemu-system-x86 qemu-system-aarch64 qemu-system-riscv qemu-system-loongarch64
# 如果不是上述系统，那么需要下载源代码自行编译，需要确保 qemu 版本 >= 8.2 (经测试，这个版本的 loongarch64 支持比较完善)
# 暂时有没有指引，欢迎使用其他系统的同学贡献代码
```

## 测试运行

```shell
cd p1
make ARCH=riscv64 run
make ARCH=aarch64 run
make ARCH=x86_64 run
# 小提示，目前 polyhal 暂时不支持 loongarch64 的关机，需要手动关机。
make ARCH=loongarch64 run
```

运行上述代码能够得到类似下述的输出：

```plain
[INFO] src/logging.rs:65 logging module initialized
init logging
[INFO] /home/yufeng/.cargo/git/checkouts/polyhal-b7d1defa7146e0b7/cff9ce7/src/riscv64/mod.rs:111 There has 1 CPU(s)
[INFO] /home/yufeng/.cargo/git/checkouts/polyhal-b7d1defa7146e0b7/cff9ce7/src/riscv64/mod.rs:113 memory region 0x80000000 - 0x88000000
init memory region 0xffffffc080000000 - 0xffffffc088000000
[kernel] exited successfully
```
部分架构可能包含一些关于关机的输出。



