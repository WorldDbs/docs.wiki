# Nodes
* Installed on macOS or Linux. Windows is not currently supported.
* 8-core CPU and 32 GB of RAM. Models with Intel® SHA Extensions (AMD Zen or higher microarchitecture, or Intel Ice Lake or higher) will run much faster.
* Enough space for storage (preferably on an SSD). The chain is growing at a rate of about 12GB per week.

# 矿工
## 处理器-CPU
* 最低8核心CPU
## 内存-RAM
* 最低128G内存
## 显卡-GPU
* 建议使用性能较强的显卡,以下经过测试

| Device Name              | Cores   |
|--------------------------|---------|
| Quadro RTX 6000          | 4608    |
| TITAN RTX                | 4608    |
| Tesla V100               | 5120    |
| Tesla P100               | 3584    |
| Tesla T4                 | 2560    |
| Quadro M5000             | 2048    |
| GeForce RTX 3090         | 10496   |
| GeForce RTX 3080         | 8704    |
| GeForce RTX 3070         | 5888    |
| GeForce RTX 2080 Ti      | 4352    |
| GeForce RTX 2080 SUPER   | 3072    |
| GeForce RTX 2080         | 2944    |
| GeForce RTX 2070 SUPER   | 2560    |
| GeForce GTX 1080 Ti      | 3584    |
| GeForce GTX 1080         | 2560    |
| GeForce GTX 2060         | 1920    |
| GeForce GTX 1660 Ti      | 1536    |
| GeForce GTX 1060         | 1280    |
| GeForce GTX 1650 SUPER   | 1280    |
| GeForce GTX 1650         | 896     |

## 硬盘-Disk
* 1TB以上NVME硬盘用于缓存存储,还需要其他硬盘用于文件存储.


# 矿工流程
|               操作               |           CPU 用量           | GPU 用量 | 内存 (32GiB 扇区) |                                                                    备注                                                                   |
|:--------------------------------:|:----------------------------:|:--------:|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------------------------:|
| 密封: 预交付（preCommit） 阶段 1 | 是 (1 核心或 1 Core-Complex) |    否    |       128GiB      | PoRep SDR编码。 不适合并行化。 核心使用量取决于 FIL_PROOFS_USE_MULTICORE_SDR  (opens new window)的值。 |
| 密封: 预交付（preCommit） 阶段 2 | 是 (当没有 GPU 时，全部核心) |    是    |       128GiB      |                                    使用波塞冬（Poseidon）哈希算法生成 Merkle 树。 仅有 CPU 时速度较慢。                                   |
|        密封: commit 阶段 1       |         是 (全部核心)        |    否    |         -         |                                                                                                                                           |
|        密封: commit 阶段 2       | 是 (当没有 GPU 时，全部核心) |    是    |      ~ 192GiB     |                                                           仅有 CPU 时速度较慢。                                                           |
|               拆封               |           是 (1 核心)          |    否    |       128GiB      |                                                                                                                                           |
|          证明 WindowPoSt         | 是 (当没有 GPU 时，全部核心) |    是    |         -         |                                   WindowPoSts 必须在 30 分钟内提交。 当没有可用的GPU时，越多的CPU越快。                                   |
|         证明 WinningPoSt         |              是              |    否    |         -         |                                           WinningPoSt 是一种强度较低的计算。 必须在25秒内完成。                                           |