# Math Rate
## FMA IPC
* Single-thread, single-block achieves IPC of 0.25. Verified by both Nsight and capturing cudaEvents.
* * Nsight suggests warp is only available 25% of cycles. Perhaps no read-after-write (RAW) dependence checking is performed
* * Once a warp issues, it is assumed to have a 4 cycle latency for FMA instructions.


![image](https://github.com/user-attachments/assets/afc7f53c-b008-4f63-b8e1-64c6f68ee127)

## IPC Chart

|Instruction | ThreadsPerBlock | NumBlocks | IPC |
|------------|-----------------|-----------|-----|
|__mul24| 128 | 1 | 0.93|
|-------|-----|---|-----|
|__fmaf| 128 | 1 | 0.92 |
|------|-----|---|------|
|__mul24 | 32 | 1 | 0.24 |
|-------|-----|---|------|




