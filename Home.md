# Ada Lovelace Arch
## SM
![image](https://github.com/user-attachments/assets/669691ae-f60e-4d12-9f2c-96fd1482c092)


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





## IPC Table

|Instruction | ThreadsPerBlock | NumBlocks | IPC | IdealIPC |
|------------|-----------------|-----------|-----|----------|
|__mul24| 128 | 1 | 0.93| 4.00 |
|__fmaf| 128 | 1 | 0.92 | 4.00 |
|__mul24 | 32 | 1 | 0.24 | 1.00 |
|__expf | 32 | 1 | 0.023 | 0.125|
|__expf | 16*32 | 1 | 0.35 | ??|
|__expf | 32*32 | 1 | 0.48 | 0.5 |
|__sinf | 32*32 | 1 | 0.48 | 0.5 |
|-------|-----|---|------|---|

## Exponential Implementation
*expf is implemented as a multi-instruction sequence. First the number is multiplied with 1/ln(2). Then potentially a table lookup is done.
        `mul.f32 	%f4, %f5, 0f3FB8AA3B;`
	`ex2.approx.f32 	%f5, %f4;`
* Max exponential throughput seems to be 0.5 per SM, compared to FP32 throughput of 4. 

## Sine-Cosine Implementation
* Sine implementation is broken into two ops
`FMUL.RZ R7, R3, 0.15915493667125701904`
`MUFU.SIN R3, R7`

* Sfpu/shared memory share a the same input fifo. Too many sfp ops can cause it to get full
![image](https://github.com/user-attachments/assets/ca8b27ad-799f-4c45-bee2-de39275cbacf)
* max warps per scheduler is 12
![image](https://github.com/user-attachments/assets/f05964bf-48f4-42cf-aa0d-30fc27eec62b)
* Nsight suggests 32 cycles per warp instruction. Sfp op is issued over 8 scheduler cycles, and each scheduler cycles is stalled by 4 cycles for potential hazard avoidance?
![image](https://github.com/user-attachments/assets/be6f5ef4-e561-46e6-a5c4-27e3265e0dd0)





