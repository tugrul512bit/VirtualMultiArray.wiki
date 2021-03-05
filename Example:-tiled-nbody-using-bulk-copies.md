```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"
#include "PcieBandwidthBenchmarker.h"
#include "CpuBenchmarker.h"

// testing
#include <iostream>
#include "omp.h"

// a simd tool from github
#include "mipp/mipp.h"
int main()
{
	const int simd = mipp::N<float>();
	std::cout<<"simd width: "<<simd<<std::endl;

	const int n = simd * 5000;
	std::cout<<"particles: "<< n <<std::endl;

	GraphicsCardSupplyDepot depot;
	VirtualMultiArray<float> xVir(n, depot.requestGpus(), 1000, 1);
	VirtualMultiArray<float> yVir(n, depot.requestGpus(), 1000, 1);
	VirtualMultiArray<float> zVir(n, depot.requestGpus(), 1000, 1);
	VirtualMultiArray<float> vxVir(n, depot.requestGpus(), 1000, 1);
	VirtualMultiArray<float> vyVir(n, depot.requestGpus(), 1000, 1);
	VirtualMultiArray<float> vzVir(n, depot.requestGpus(), 1000, 1);

	mipp::Reg<float> smoothing = 0.0001f;
	// mapped array access
	{
		CpuBenchmarker bench(((size_t)n) * n * sizeof(float) * 3, "mapped access");
		const int tileSize = 1000;
		const int regTile = 100;
		#pragma omp parallel for
		for (int i = 0; i < n; i += regTile)
		{
			mipp::Reg<float> x0[regTile];
			mipp::Reg<float> y0[regTile];
			mipp::Reg<float> z0[regTile];

			mipp::Reg<float> fx0[regTile];
			mipp::Reg<float> fy0[regTile];
			mipp::Reg<float> fz0[regTile];

			for(int j=0;j<regTile;j++)
			{
				x0[j] = xVir.get(i+j);
				y0[j] = yVir.get(i+j);
				z0[j] = zVir.get(i+j);
				fx0[j]=0.0f;
				fy0[j]=0.0f;
				fz0[j]=0.0f;
			}

			for (int ii = 0; ii < n; ii += tileSize)
			{
				std::vector<float> simdVecX = xVir.readOnlyGetN(ii, tileSize);
				xVir.mappedReadWriteAccess(ii, tileSize, [&,ii](float* ptrX1) {
					float* __restrict__ const ptrX = ptrX1 + ii;
					yVir.mappedReadWriteAccess(ii, tileSize, [&,ii](float* ptrY1) {
						float* __restrict__ const ptrY = ptrY1 + ii;
						yVir.mappedReadWriteAccess(ii, tileSize, [&, ii](float* ptrZ1) {
							float* __restrict__ const ptrZ = ptrZ1 + ii;


							for (int ld = 0; ld < tileSize; ld += simd)
							{
								mipp::Reg<float> x = mipp::load(ptrX + ld);
								mipp::Reg<float> y = mipp::load(ptrY + ld);
								mipp::Reg<float> z = mipp::load(ptrZ + ld);


								for(int reg = 0; reg < regTile; reg++)
								{
									const mipp::Reg<float> dx = mipp::sub(x,x0[reg]);
									const mipp::Reg<float> dy = mipp::sub(y,y0[reg]);
									const mipp::Reg<float> dz = mipp::sub(z,z0[reg]);
									const mipp::Reg<float> dx2 = mipp::mul(dx,dx);
									const mipp::Reg<float> dy2 = mipp::mul(dy,dy);
									const mipp::Reg<float> dz2 = mipp::mul(dz,dz);
									const mipp::Reg<float> dxy2 = mipp::add(dx2,dy2);
									const mipp::Reg<float> dz2s = mipp::add(dz2,smoothing);
									const mipp::Reg<float> smoothed = mipp::add(dxy2,dz2s);
									const mipp::Reg<float> r = mipp::rsqrt(smoothed);
									const mipp::Reg<float> r3 = mipp::mul(mipp::mul(r, r), r);

									fx0[reg] = mipp::fmadd(dx, r3, fx0[reg]);
									fy0[reg] = mipp::fmadd(dy, r3, fy0[reg]);
									fz0[reg] = mipp::fmadd(dz, r3, fz0[reg]);
								}


							}
						}, false, true, false);
					}, false, true, false);
				}, false, true, false);

			}

			for(int j=0;j<regTile;j++)
			{
				vxVir.set(i+j, vxVir.get(i+j) + mipp::hadd(fx0[j]));
				vyVir.set(i+j, vyVir.get(i+j) + mipp::hadd(fy0[j]));
				vzVir.set(i+j, vzVir.get(i+j) + mipp::hadd(fz0[j]));
			}

		}
	}

	return 0;
}


```
Ubuntu 18.04 LTS, g++-10, fx8150 (2.1GHz) output:

```
simd width: 8
particles: 40000
mapped access: 4547373914 nanoseconds     (bandwidth = 4222.22 MB/s) 
```