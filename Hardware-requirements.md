# Nodes
* Installed on macOS or Linux. Windows is not currently supported.
* 8-core CPU and 32 GB of RAM. Models with Intel® SHA Extensions (AMD Zen or higher microarchitecture, or Intel Ice Lake or higher) will run much faster.
* Enough space for storage (preferably on an SSD). The chain is growing at a rate of about 12GB per week.

# Miners
## Processor-CPU
* A minimum of 8-core CPU
## Memory-RAM
* A minimum of 128G 
## Graphics card - GPU
* A high performance graphics card is recommended, and the following has been tested.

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

## Hard disk-Disk
* 1TB+ NVME hard disk for cache and storage, and additional hard drives are required for file storage.


# Process for miners
|               Operation              |           CPU usage           | GPU usage | Memory (32GiB sectors) |                                                                    Remarks                                                                   |
|:--------------------------------:|:----------------------------:|:--------:|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------------------------:|
| Seal: pre-commit Phase 1 | Yes (1 Core or 1 Core-Complex) |    No    |       128GiB      | PoRep SDR encoding. Not suitable for parallelization. Core usage depends on the value of FIL_PROOFS_USE_MULTICORE_SDR (opens new window). |
| Seal: preCommit Phase 2 | Yes (all cores when no GPU is available) |    Yes    |       128GiB      |                                    Uses the Poseidon hashing algorithm to generate Merkle trees. Slower when only CPU is available.                                   |
|        Seal: commit Phase 1       |         Yes (all core)        |    No    |         -         |                                                                                                                                           |
|        Seal: commit Phase 2       | Yes (all cores when no GPU is available) |    Yes    |      ~ 192GiB     |                                                           Slower when only CPU is available.                                                           |
|               Unpacking               |         Yes (1 core)          |    No    |       128GiB      |                                                                                                                                           |
|          Proof of WindowPoSt         | Yes (all cores when no GPU is available) |    Yes    |         -         |                                   WindowPoSts must be submitted within 30 minutes. When there are no GPUs available, the more CPUs, the faster.                                   |
|         Proof of WinningPoSt         |              Yes              |    No    |         -         |                                           WinningPoSt is a less intensive calculation. It must be completed within 25 seconds.                                           |