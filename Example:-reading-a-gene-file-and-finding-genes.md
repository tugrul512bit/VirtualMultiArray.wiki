```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"


// testing
#include <iostream>
#include <fstream>
#include <omp.h>
#include <sstream>
#include <string>




void readFile(std::string inFile, VirtualMultiArray<char> & va, const size_t n)
{
	std::ifstream bigFile(inFile);
	constexpr size_t bufferSize = 1024*1024;

	size_t ctr = 0;
	for (size_t i = 0; i < n; i += 1024 * 1024)
		va.mappedReadWriteAccess(i, 1024 * 1024, [i](char* ptr) { for (size_t j = i; j < i + 1024 * 1024; j++) ptr[j] = '\0'; });

	while (bigFile)
	{
		if (ctr + bufferSize >= n)
			throw std::invalid_argument("Error: array overflow.");
		
		va.mappedReadWriteAccess(ctr, bufferSize, [&,ctr](char * ptr) {
			bigFile.read(ptr+ctr, bufferSize);			
		}, false, false, true);		
		ctr+=bufferSize;
	}

	
}

int main_(int argC, char** argV)
{
	try
	{
		GraphicsCardSupplyDepot depot;
		
		const size_t n1 = 1024ull * 1024 * 600;
		const size_t n2 = 1024ull * 1024 * 1500;

		const size_t pageSize = 1024*128;
		const int maxActivePagesPerGpu = 10;

		VirtualMultiArray<char> file1(n1, depot.requestGpus(), pageSize, maxActivePagesPerGpu, {0,3,3});
		VirtualMultiArray<char> file2(n2, depot.requestGpus(), pageSize, maxActivePagesPerGpu, { 0,3,3 });
		
		{
			std::cout << "influenza.faa read 550MB:" << std::endl;
			std::chrono::milliseconds t1 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			readFile("influenza.faa", file1, n1);
			std::chrono::milliseconds t2 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			std::cout << (t2.count() - t1.count()) << "ms" << std::endl;
			std::cout << "---------------------------------" << std::endl;
		}

		{
			std::cout << "influenza.fna read 1400MB:" << std::endl;
			std::chrono::milliseconds t1 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			readFile("influenza.fna", file2, n2);
			std::chrono::milliseconds t2 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			std::cout << (t2.count() - t1.count()) << "ms" << std::endl;
			std::cout << "---------------------------------" << std::endl;
		}
		
		for(int i=0;i<10;i++)
		{
			char test = '>';
			std::chrono::milliseconds t1 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			std::vector<size_t> index = file1.find(test, test, 1000000);			
			std::chrono::milliseconds t2 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			std::cout << (t2.count() - t1.count()) << "ms" << std::endl;
			std::cout << "genes found: " << index.size() << std::endl;
			std::string str;
			std::cout << "index["<<i<<"]=" << index[i] << std::endl;
			for (int j = index[i]; j < index[i]+120; j++)
			{
				str += std::string(1, file1.get(j));
			}
			std::cout << str<<"..." << std::endl;

			std::cout << "---------------------------------" << std::endl;
		}

		for (int i = 0; i < 10; i++)
		{
			char test = '>';
			std::chrono::milliseconds t1 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			std::vector<size_t> index = file2.find(test, test, 1000000);
			std::chrono::milliseconds t2 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
			std::cout << (t2.count() - t1.count()) << "ms" << std::endl;
			std::cout << "genes found: " << index.size() << std::endl;
			std::string str;
			std::cout << "index[" << i << "]=" << index[i] << std::endl;
			for (int j = index[i]; j < index[i] + 120; j++)
			{
				str += std::string(1, file2.get(j));
			}
			std::cout << str << "..." << std::endl;

			std::cout << "---------------------------------" << std::endl;
		}
	}
	catch (std::exception& ex)
	{
		std::cout << ex.what();
		return 0;
	}
	return 0;
}
```