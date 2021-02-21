```cpp
#include"examples/FastaGeneIndexer.h"
#include"CpuBenchmarker.h"
#include<omp.h>
#include<random>
int main(int argC, char** argV)
{
	std::string fileName = std::string(argV[argC-1]);

	try
	{
		FastaGeneIndexer genes;
		{
			CpuBenchmarker bench(0,"init");
			genes = FastaGeneIndexer(fileName);
		}
		std::cout<<"Number of gpu channels: "<<genes.numGpuChannels()<<std::endl;

		// testing
		std::cout<<genes.get(10000)<<std::endl;
		std::cout<<genes.n()<<std::endl;

		// first read
		{
			CpuBenchmarker bench(genes.getSize(0),"first read");
			std::string sequence = genes.get(0);
		}

		// cached read
		for(int i=0;i<10;i++)
		{
			CpuBenchmarker bench(genes.getSize(0),"cached read");
			std::string sequence = genes.get(0);
		}

		// 10000 sequential read multithreaded
		{
			size_t size = 0;
			for(int i=0;i<10000;i++) size+=genes.getSize(i);
			CpuBenchmarker bench(size,"10000 sequential read multithreaded");
			#pragma omp parallel for
			for(int i=0;i<10000;i++)
			{

				std::string sequence = genes.get(i);
			}
		}

		// 10000 strided sequential read multithreaded
		{
			size_t size = 0;
			for(int i=0;i<10000;i++) size+=genes.getSize(i);
			CpuBenchmarker bench(size,"10000 strided sequential read multithreaded");
			#pragma omp parallel for
			for(int i=0;i<10;i++)
			{
				for(int j=0;j<1000;j++)
				{
					std::string sequence = genes.get(i*1000 + j);
				}
			}
		}

		// 10000 random read multithreaded
		{
			auto f= [](const int & min, const int & max) {
			    static thread_local std::mt19937 generator;
			    std::uniform_int_distribution<int> distribution(min,max);
			    return distribution(generator);
			};
			size_t size = 0;
			CpuBenchmarker bench(size,"10000 random read multithreaded",10000);
			#pragma omp parallel for
			for(int i=0;i<100;i++)
			{
				for(int j=0;j<100;j++)
				{

					std::string sequence = genes.get(f(0,genes.n()-1));
				}
			}
		}

	}
	catch (std::exception& ex)
	{
		std::cout << ex.what();

	}
	return 0;
}

```

output:

```
init: 18914463423 nanoseconds    
Number of gpu channels: 6
>gi|47680940|gb|AY586445|Influenza A Virus (A/mallard/Italy/43/01(H7N3)) PB2 gene, partial cds
ATGGAGAGAATAAAAGAACTAAGGGATTTGATGTCGCAGTCTCGCACTCGCGAGATACTGACAAAAACCA
CTGTGGACCATATGGCCATAATCAAGAAATATACGTCAGGAAGACAGGAGAAAAATCCTGCTCTTAGGAT
GAAATGGATGATGGCAATGAAATATCCGATTACAGCAGACAAAAGGATAATGGAGATGATCCCTGAAAGA
AATGAGCAAGGTCAAACTCTTTGGAGCAAAACAAATGATGCTGGATCAGACAGAGTGATGGTGTCACCTC
TGGCTGTGACGTGGTGGAATAGAAATGGACCAACGACAAGTACAGTCCATTATCCAAAGGTTTATAAAAC
CTACTTTGAAAAAGTCGAAAGGTTAAAGCATGGAACCTTCGGTCCCGTTCACTTTCGAAATCAGGTTAAA
ATACGCCGCAGGGTTGATATAAACCCGGGCCATGCAGATCTTAGTGCTAAAGAAGCACAAGATGTCATCA
TGGAGGTTGTTTTCCCAAACGAAGTCGGAGCCAGGATATTGACATCAGAGTCACAGTTAACAATAACAAA
GGAGAAGAAGGAGGAGCTTCAGGACTGTAAGATTGCTCCTTTAATGGTGGCATACATGTTGGAGAGAGAA
CTGGTTCGCAAAACCAGATTCCTACCAGTAGCTGGCGGGACAAGCAGCGTGTATATCGAGGTGTTGCACT
TGACTCAAGGGACCTGCTGGGAACAAATGTACACACCGGGAGGGGAGGTGAGAAATGATGATGTTGATCA
GAGTTTAATTATTGCTGCTAGAAATATTGTTAGGAGAGCAACAGTATCAGCAGACCCGTTGGCCTCGCTC
TTGGAGATGTGCCATAGTACACAAATTGGCGGAATAAGGATGGTGGACATCCTTAGACAAAACCCAACAG
AAGAGCAAGCTGTGGATATATGCAAAGCAGCAATGGGTCTAAGGATCAGTTCATCCTTCAGCTTTGGAGG
TTTCACTTTCAAAAGAACAAGT

817587
first read: 56789 nanoseconds     (bandwidth = 26.62 MB/s)     
cached read: 6241 nanoseconds     (bandwidth = 242.27 MB/s)     
cached read: 3652 nanoseconds     (bandwidth = 414.02 MB/s)     
cached read: 2957 nanoseconds     (bandwidth = 511.33 MB/s)     
cached read: 3168 nanoseconds     (bandwidth = 477.27 MB/s)     
cached read: 3116 nanoseconds     (bandwidth = 485.24 MB/s)     
cached read: 3086 nanoseconds     (bandwidth = 489.95 MB/s)     
cached read: 3299 nanoseconds     (bandwidth = 458.32 MB/s)     
cached read: 2923 nanoseconds     (bandwidth = 517.28 MB/s)     
cached read: 3264 nanoseconds     (bandwidth = 463.24 MB/s)     
cached read: 3292 nanoseconds     (bandwidth = 459.30 MB/s)     
10000 sequential read multithreaded: 25881354 nanoseconds     (bandwidth = 489.90 MB/s)     
10000 strided sequential read multithreaded: 21545301 nanoseconds     (bandwidth = 588.50 MB/s)     
10000 random read multithreaded: 72617584 nanoseconds     (throughput = 7261.76 nanoseconds per iteration) 
```