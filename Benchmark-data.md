Test system:

* GT1030 (2GB, 4x v2.0 pcie lanes), K420 (2GB, 8x v2.0 pcie lanes), K420 (2GB, 4x v2.0/1.1 pcie lanes)
* FX8150 (2.1GHz, no turbo)
* 4GB RAM (1333MHz, single channel ddr3)
* Ubuntu 18.04 LTS (g++ compiler for C++17)

```
// testing method                      object size   throughput    page size    cpu threads       total objects     active pages per gpu   RAM   VRAM
// uniform distribution random access  44 bytes      3.1   MB/s    128 objects  8                 100k              4
// uniform distribution random access  4kB           238.3  MB/s   1   object   8                 100k              4
// serial access per thread            4kB           496.4 MB/s    1   object   8                 100k              4
// serial access per thread            4kB           2467.0MB/s    32  objects  8                 100k              4
// serial access per thread            44 bytes      142.9 MB/s    32  objects  8                 100k              4
// serial access per thread            44 bytes      162.3 MB/s    32  objects  8                 1M                4
// serial access per thread            44 bytes      287.0 MB/s    1k  objects  8                 1M                4
// serial access per thread            44 bytes      140.8 MB/s    10k objects  8                 10M               4
// serial access per thread            44 bytes      427.1 MB/s    10k objects  8                 10M               100
// serial access per thread            44 bytes      299.9 MB/s    10k objects  8                 100M              100                    900MB 4.5GB
// serial access per thread            44 bytes      280.5 MB/s    10k objects  8                 100M              50                     600MB 4.5GB
// serial access per thread            44 bytes      249.1 MB/s    10k objects  8                 100M              25                     400MB 4.5GB
// serial access per thread            44 bytes      70.8  MB/s    100kobjects  8                 100M              8                      700MB 4.5GB
// serial access per thread            44 bytes      251.1  MB/s   1k  objects  8                 100M              1000                   1GB   4.5GB
// interleaved threading per object    44 bytes      236.1  MB/s   1k  objects  8                 100M              1000                   1GB   4.5GB
// interleaved threading per object    44 bytes      139.5  MB/s   32  objects  8                 100M              1000                   700MB 4.5GB
// interleaved threading per object    44 bytes      153.6  MB/s   32  objects  8                 100M              100                    500MB 4.5GB
// interleaved threading per object    4kB           2474.0 MB/s   32  objects  8                 1M                5                      400MB 4.2GB
// for 128kB object size, nearly maximum throughput of 3.5GB/s on both random-access and sequential-access
```

This virtual array is not meant for basic data types like int, float, etc. Only 4-byte access is not efficient due to software-side API latencies and pcie copy latencies. While a 44byte particle object achieves 140-150MB/s, "int" data type only achieves 300MB/s despite being 1/10 size. The bigger the object, the better the efficiency.