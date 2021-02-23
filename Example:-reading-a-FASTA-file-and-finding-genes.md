Using FastaGeneIndexer header, ```.faa``` / ```.faa``` FASTA formatted files can be read and put into combined video-memories of all graphics cards, compressed with Huffman Encoding. (Some files get up to 4x compression, some only get 40%)

Initialization does 3 passes (1 for building Huffman Tree, 1 for counting bits, 1 for building virtual memory with the encoded bits) and accessing an index (for gene sequence or descriptor) takes at most 2-3 microseconds / iteration throughput in multi-threaded reads and ~15 microseconds / iteration in single-threaded reads. (for fx8150 at 2.1GHz CPU, 1333MHz DDR3 single channel RAM and 3x graphics cards) 

```cpp
#include"examples/FastaGeneIndexer.h"
#include"CpuBenchmarker.h"
#include<omp.h>
#include<random>
#include<atomic>
int main(int argC, char** argV)
{
	std::string fileName = std::string(argV[argC-1]);

	try
	{
		FastaGeneIndexer fasta(fileName,true);
		std::cout<<fasta.getDescriptor(0)<<std::endl;
		std::cout<<fasta.getSequence(0)<<std::endl;

		for(int j=0;j<100;j++)
		{
			CpuBenchmarker bench;
			const int n = fasta.n();
			std::atomic<size_t> total;
			total.store(0);


			#pragma omp parallel for
			for(int i=0;i<n;i++)
			{
				std::string tmp = fasta.getSequence(i);
				total.fetch_add(tmp.length());
			}
			std::cout<<total.load()<<" bytes read"<<std::endl;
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
total bytes (padded to 16-MB multiple): 50331648
Generating Huffman Tree for descriptors and sequences.
Progress: 1/3
Progress: 2/3
-------------------------------------
0: 0 1 1 
1: 0 1 0 0 
2: 0 0 1 1 
3: 0 0 1 0 
4: 0 0 0 1 
5: 0 0 0 0 
6: 1 0 0 0 0 
7: 1 0 0 0 1 
8: 0 1 0 1 1 
9: 0 1 0 1 0 
G: 1 0 0 1 
I: 1 0 1 0 
L: 1 0 1 1 
R: 1 1 0 0 
T: 1 1 0 1 
_: 1 1 1 0 
g: 1 1 1 1 
-------------------------------------
-------------------------------------
A: 1 1 
C: 0 1 
G: 0 0 
T: 1 0 
-------------------------------------
Counting number of bits to produce.
Progress: 1/3
Progress: 2/3
descriptor: 2781779 bits, sequence: 78626804 bits
Compression: from 50.3316 MB (padded to 16MB-multiple) to 10.1761 MB
Allocating virtual array.
Filling virtual array with bits of file.
Progress: 1/3
Progress: 2/3
ct0=53527
Written 10176073 bytes (10.1761 MB) to virtual array
Descriptor: 53527 53527
Sequence: 53527 53527
TRIGL_g000010
CATCAAAAAGCAACATTCCCGGTAATAATACGCATTCTATACAAGCGTTCTTTGCAGAAAACACTGGGCTCAAATTTAGAAAATATTCAGCCGTGAGCTCGCAACGCATAAACGTCTTTTATTGCTGGCGAATGCAGGCCTCTAGGATAGCCGGAGTGCCATTTCTTGAAGAAGAGCACGTTTTTGTGATGCATTGATCACATGGTTTGTTTCAGCATTCTCAAGCACATCGGTTATAATTGCAGCAGCATGACCAAGAGATTCCTCGACTGCTTTCTTCAACATGAATGCCTGGCCATGCTGCGATATGGAAAATGTACATGGTTGCTGATACCAGGGCTCCCCATCAATGTGAACAGGCAGCGGAGCAAAGAGCTGTATCTTAATAGACTGCCCTTGAGCAAGCCTTCGGGCGCGAGAAAGCCCCACCTGAAGCTTCCCAAGATGCCATGTCCCAGATATGCTTACGACTTCAAGTATCTTATCATGCATTGATTGTGGATCAAAATTATCATAGGTCTCGTCCTCATTTTGCCATAGATCTACACCACCCATGTAGCTACCAATGTTTGCAACAAGGACACCTTCAGCATCCTCAGGGACCTCTATCTCAAGACCATCTACTTCCACACGAACTTGCCAAGGAAAATCAGCAAAAGTTCTATCCATTATACTTTTTGCACCTTCTCGAGCATAAAGCACTTTATTCATGAACTGACTGTAGAACAACTCTGGATTCTCCTCTCGTAGATTATGAATGTCCAGAGCAACCTTCGCATCGCACCCAATTCCAAGATAATTGTTCATAAACTTTGGCTGCAGAAGCTGTTTGCCTTCATTATTCATGATCGTAACCTTCCACCGGTCGAGAATAGTCACAGCAGCATGCTCTATCTGGTGTAAAAAAGTAAATAGGCCTCCCTGTTTCTCCACTGCACCCATCCCACCACCCCAGGATAAAACTCTGGCAAGATCATTGCCAGTGCCAGCAGGTAGAATAGCAACAGGGGGAGGAGAAACGAAATTTTGCTTGTCTATGGCATTCAGAACCCACCCCACAGTACCATCTCCTCCACATACGAGAACTCTGAAGTGAGGCACCTTTCTGAATAAATAAAGACCCACCTCTGGGCCTTGTGCTGAGCTCAACTCAAATACCTGAACAGGATTAAGAAGGATATTCATCTGTTGCTTGAGAGAGTCCCCTCGACGAGCTCCACTTTTCTTGTTAATGAAAACCAACAAAGGCCTTGCATCTGCAGGCAAATCAACCAATTCATATCTTTGTTTCATCCGTACAGAATCATCCTTCTGATTGATTGATCCGCTTCTTTTCAACCCAGAGGTTGATTCAGTCTTGTTATCCCCAGCTCCATCATTATGTGAAACTCCTGTGCTGATTTCTCCATTGCGATTCTCATCCATTTGGCAAGAACCATTCACCGCTGGATTTGACTCTGCAGTGTTCTCTGTGGATGTATCAGCATTGCCACTGTGTCTAATGTCAGCAGAAGTTTCAGTTCCCTGTTTGTATTTCTTGCTTTGACTCCGGATAGTTGCACGTACCGATGAAGCAATTTCATTAGCTCCATATGTGATAGAGCTCAAAAATGCACCCGCAGAACTACGGTTCAACTCCTTGACAAAAAGTGGTGACAGGATCAACCTTTTGAAGGGGCCTAAATCACAAATGTCGCCTGTCTCGGTAGTCATATTAGTGTGGCAATCTACATGAACCAGTCGTTGACACCACAAGCAATACCATATAGGGGAACCACCAAGAAATGATCCACTACACGGCTCTTCACAGGAGCTACAGAAAGAAGTTTCATCAGGTAGATCCGTCATCTCTGTCCAACGAACAGTCCACTGATGCACGACATTATCATTTCCAAACATAGATACACACTTGCAATCCTTCTGAGCACTTGAGGAACACTCAAAATGAGCTACTGCACCACAAATGCTGCATCGATAGATATCTGAAGTGACAGCGGAACCAAGAGTTTGAGAAGGCGATGCATTCTTCAAGCACACACAGCAGTTTTGGTTCTTGCCACGCAACCCAAACTCCAGCTCCCAAGAATGAGGCGCCGTAGGAACCTTGTGCCTTGCCTTGGGATTTTTCTTCGACCGGGCTATAGCTTTCATCCAACTTAAATTGATATTGCGTCTCCATTGGAAGGCTGTGTAAAATATAGTGACTATTCCAACAAAGGCAGCTGCGAAACAAGAGATAACAAAGAAACGAGACTCGGCCAATTCTGCGGGGCTCTTATTGTTTCGGATGGAAAACCATGTATCAATTTCTTTATCATCATCCATCGCTCAACTAAACACTTAATCTCTACTCTACTTCCTCATCCCTGCCCCAAAGAAACTGTATAAAGTAATAAACATGAGCGCTGCACCTCAAAACCCACGCTCCTCAATCCTTGATGAAAATCACCACCGAATCCCC
39313402 bytes read
325135909 nanoseconds    
39313402 bytes read
317312739 nanoseconds    
39313402 bytes read
320004062 nanoseconds    
39313402 bytes read
319225499 nanoseconds    
39313402 bytes read
317186466 nanoseconds    
39313402 bytes read
315916955 nanoseconds    
39313402 bytes read
316430054 nanoseconds    
39313402 bytes read
319671110 nanoseconds    
39313402 bytes read
322340058 nanoseconds    
39313402 bytes read
331336449 nanoseconds    
39313402 bytes read
318090225 nanoseconds    
39313402 bytes read
320560842 nanoseconds    
39313402 bytes read
319894037 nanoseconds    
39313402 bytes read
317112113 nanoseconds    
39313402 bytes read
316913149 nanoseconds    
39313402 bytes read
317999041 nanoseconds    
39313402 bytes read
318700602 nanoseconds    
39313402 bytes read
317365987 nanoseconds    
39313402 bytes read
318075831 nanoseconds    
39313402 bytes read
338907332 nanoseconds    
39313402 bytes read
319903978 nanoseconds    
39313402 bytes read
319212497 nanoseconds    
39313402 bytes read
321914640 nanoseconds    
39313402 bytes read
317930296 nanoseconds    
39313402 bytes read
318849221 nanoseconds    
39313402 bytes read
318399486 nanoseconds    
39313402 bytes read
318385810 nanoseconds    
39313402 bytes read
318220079 nanoseconds    
39313402 bytes read
319113148 nanoseconds    
39313402 bytes read
315418220 nanoseconds    
39313402 bytes read
319356485 nanoseconds    
39313402 bytes read
320073386 nanoseconds    
39313402 bytes read
315925499 nanoseconds    
39313402 bytes read
317572216 nanoseconds    
39313402 bytes read
319692302 nanoseconds    
39313402 bytes read
316316526 nanoseconds    
39313402 bytes read
316849496 nanoseconds    
39313402 bytes read
317778969 nanoseconds    
39313402 bytes read
317346043 nanoseconds    
39313402 bytes read
316692811 nanoseconds    
39313402 bytes read
318255221 nanoseconds    
39313402 bytes read
318155818 nanoseconds    
39313402 bytes read
316805286 nanoseconds    
39313402 bytes read
317940116 nanoseconds    
39313402 bytes read
316895165 nanoseconds    
39313402 bytes read
321201355 nanoseconds    
39313402 bytes read
317616020 nanoseconds    
39313402 bytes read
326672555 nanoseconds    
39313402 bytes read
315998640 nanoseconds    
39313402 bytes read
315968594 nanoseconds    
39313402 bytes read
316574394 nanoseconds    
39313402 bytes read
317099271 nanoseconds    
39313402 bytes read
316363453 nanoseconds    
39313402 bytes read
316635738 nanoseconds    
39313402 bytes read
435390810 nanoseconds    
39313402 bytes read
321252045 nanoseconds    
39313402 bytes read
316824106 nanoseconds    
39313402 bytes read
315193277 nanoseconds    
39313402 bytes read
315405046 nanoseconds    
39313402 bytes read
316431505 nanoseconds    
39313402 bytes read
315591396 nanoseconds    
39313402 bytes read
317694268 nanoseconds    
39313402 bytes read
323118348 nanoseconds    
39313402 bytes read
315675442 nanoseconds    
39313402 bytes read
316142264 nanoseconds    
39313402 bytes read
319354810 nanoseconds    
39313402 bytes read
315271136 nanoseconds    
39313402 bytes read
316655894 nanoseconds    
39313402 bytes read
315986092 nanoseconds    
39313402 bytes read
317298981 nanoseconds    
39313402 bytes read
315903019 nanoseconds    
39313402 bytes read
358587910 nanoseconds    
39313402 bytes read
456720958 nanoseconds    
39313402 bytes read
320726269 nanoseconds    
39313402 bytes read
322668316 nanoseconds    
39313402 bytes read
315926617 nanoseconds    
39313402 bytes read
314646547 nanoseconds    
39313402 bytes read
330420442 nanoseconds    
39313402 bytes read
317947616 nanoseconds    
39313402 bytes read
316910624 nanoseconds    
39313402 bytes read
320618358 nanoseconds    
39313402 bytes read
317423528 nanoseconds    
39313402 bytes read
316621340 nanoseconds    
39313402 bytes read
317050290 nanoseconds    
39313402 bytes read
315989025 nanoseconds    
39313402 bytes read
316520017 nanoseconds    
39313402 bytes read
316337940 nanoseconds    
39313402 bytes read
328412462 nanoseconds    
39313402 bytes read
315664376 nanoseconds    
39313402 bytes read
316646891 nanoseconds    
39313402 bytes read
317108113 nanoseconds    
39313402 bytes read
316182689 nanoseconds    
39313402 bytes read
317021625 nanoseconds    
39313402 bytes read
317556438 nanoseconds    
39313402 bytes read
317116486 nanoseconds    
39313402 bytes read
317381662 nanoseconds    
39313402 bytes read
317840542 nanoseconds    
39313402 bytes read
316946559 nanoseconds    
39313402 bytes read
318690454 nanoseconds    
39313402 bytes read
316348171 nanoseconds    
```