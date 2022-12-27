## firefly3399

`peak A72`: 1.8GHz *2MLA * 4 float/neon = `14.4 GFlops`
- test with MegPeak: `fmla_x2 throughput: 1.116263 ns 14.333539 GFlops latency: 7.808628 ns`
- test with tengine 16x4 kernel: 
```
firefly@chun:~/chun/Tengine_gemm_tutorial/step3$ taskset 0x10 ./test 
[m n k]:        512 512 512
[tengine 4x16]: 22.13 ms        , GFLOPS = 12.129880
```
> 12.12988/14.4 = 0.8423

✔️ this kernel can attained 84.23% peak performance