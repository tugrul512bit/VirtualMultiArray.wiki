Header of cache: https://github.com/tugrul512bit/FastaGeneIndexer/blob/main/FastaGeneIndexer.h

```cpp

#include "FastaGeneIndexer.h"
#include "CpuBenchmarker.h"
int main(int argC, char** argV)
{
    try
    {
        bool debug = true;
        // read text file containing descriptors + sequences and generate Huffman Tree
        // encode into virtual array
        FastaGeneIndexer cache("./data/influenza.fna", debug); 
        
        {
            CpuBenchmarker bench(0,"read 1");
            // decode sequence from video memory
            std::cout<<cache.getSequence(0)<<std::endl;
        }

        {
            CpuBenchmarker bench(0,"read 2 same location");
            cache.getSequence(0);
        }

        // heating cpu
         for(int i=0;i<10000;i++)
         {
             cache.getSequence(i);
         }

         size_t count=0;
         {
             CpuBenchmarker bench(0,"read 10k sequences, single thread",10000);
             for(int i=0;i<10000;i++)
             {
                 count += cache.getSequence(i).size();
             }
         }

         {
             CpuBenchmarker bench(count,"read 10k sequences, multi-thread",10000);

             #pragma omp parallel for
             for(int i=0;i<10000;i++)
             {
                 cache.getSequence(i);
             }
         }
    }
    catch(std::exception & e)
    {
        std::cout<< e.what() <<std::endl;
    }
    return 0;
}


```

output:

```
AGCAAAAGCAGGAGTTCAAAATGAATCCAAATCAGAAAATAATAACCATTGGGTCAATCTGTATGGGGATCGGAATAATCAGCCTAATATTACAAATTGGAAACATAATCTCAATGTGGGTTAGTCATTCAATTCAGACTGAAAATCAAAATCACCATGAAGCATGCAACCCAAGCATTGCTGGACAGGATGCAGCTTCAGTGGCACTAGCAGGCAATTCCTCTCTTTGTCCCATTAGTGGGTGGGCTATATACAGTAAAGACAATGGTATAAGAATTGGCTCCAAAGGAGACGTATTTGTCATAAGAGAGCCATTTATTTCATGCTCTCACTTGGAATGCAGGACCTTTTTTCTGACTCAGGGCGCCTTGTTGAATGACAAACACTCAAATGGAACCGTTAAAGACAGAAGCCCTTATAGAACCTTGATGAGCTGTCCTGTTGGTGAAGCTCCTTCTCCCTACAATTCAAGGTTCGTGTCGGTTGCATGGTCAGCAAGTGCCTGCCATGATGGCATGGGTTGGCTAACAATCGGAATTTCTGGTCCAGATAATGGAGCAGTGGCTGTATTAAAATACAATGGTATAATAACAGACACCATCAAAAGTTGGAAAAATAACATATTGAGAACGCAAGAGTCTGAATGTGCCTGTATAAATGGTTCATGTTTCACTATAATGACCGATGGCCCAAGTAATGGGCAGGCCTCGTACAAAATTTTCAAGATAGAAAAGGGGAAGGTAGTCAAATCAAGTGAATTAAATGCACCTAATTACCACTACGAGGAATGTTCTTGTTATCCTGATGCAGGTGAAGTAATGTGTGTATGCAGGGATAATTGGCATGGTTCGAATCGACCATGGGTGTCTTTCAATAAAAACCTTGATTATCAAATAGGTTACATCTGCAGTGGGGTTTTTGGTGATAATCCACGACCCAATGATGGAACAGGCAGCTGTGGTCCAGTGTCTTCTAATGGAGCATATGGGATAAAGGGGTTCTCATTTAAGTATGGTAATGGTGTTTGGATAGGGAGAACCAAAAGCACTAGTTCCAGAAGCGGGTTTGAGATGATTTGGGATCCCAATGGATGGACAGAAACTGACAGCAGTTTCTCTGTGAAGCAAGATATTGTAGCAATAACTGATTGGTCGGGATATAGCGGGAGTTTCGTCCAACACCCTGAATTAACAGGGTTGGACTGCATGAGGCCTTGTTTCTGGGTTGAACTGATCAGGGGACGGCCCAACCACAATACGATCTGGACTAGTGGGAGCAGCATTTCCTTCTGTGGTGTGAACAGCGATACTGTAGGTTGGTCTTGGCCAGACGGTGCTGAGTTGCCATTCACCATTGACAAGTAGTTTGTTCAAAAAAACTCCTTGTTTCTACT
read 1: 157612 nanoseconds    
read 2 same location: 40811 nanoseconds    
read 10k sequences, single thread: 300193019 nanoseconds     (throughput = 30019.30 nanoseconds per iteration) 
read 10k sequences, multi-thread: 52944995 nanoseconds     (bandwidth = 214.56 MB/s)      (throughput = 5294.50 nanoseconds per iteration) 

```

Lower response time than HDD, can store up to 24 GB (with A,C,G,T nucleotide sequence + 3x 2GB graphics cards), 

System: FX8150 2.1GHz, 1 channel 1333MHz DDR3 RAM, 3x low-end graphics cards with pciev2.0 4x-8x-4x connections.

When CPU is 3.6GHz, bandwidth increases to 295MB/s, single thread **latency becomes 17 microseconds**. Expected performance for a 8 thread Ryzen cpu: 600-700 MB/s. Threadripper: 1.5GB/s.

Expected latency for Amd Ryzen/ Intel i7: closer to latency of pcie connection which is 1-2 microseconds.