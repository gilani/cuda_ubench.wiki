# Math Rate
## FMA IPC
* Single-thread, single-block achieves IPC of 0.25. Verified by both Nsight and capturing cudaEvents.
* * Nsight suggests warp is only available 25% of cycles. Perhaps no read-after-write (RAW) dependence checking is performed
* * Once a warp issues, it is assumed to have a 4 cycle latency for FMA instructions.
![image](https://github.com/user-attachments/assets/afc7f53c-b008-4f63-b8e1-64c6f68ee127)
* * Increasing numThreads to 128 creates 4 warps.The 4 warps seem to be allocated to the four sub-partitions of the SM.
* * Consequently, the overall IPC per SM get to about 1 (0.93+) but it really should have been close to 4.
* * Nsight still suggests that each scheduler has 1 warp available about 25% of the time.

![image](https://github.com/user-attachments/assets/9381e258-91ad-4d94-b932-4633d4117e36)





## IPC Chart

|Instruction | ThreadsPerBlock | NumBlocks | IPC |
|------------|-----------------|-----------|-----|
|__mul24| 128 | 1 | 0.93|
|-------|-----|---|-----|
|__fmaf| 128 | 1 | 0.92 |
|------|-----|---|------|
|__mul24 | 32 | 1 | 0.24 |
|-------|-----|---|------|




