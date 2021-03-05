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

	const int n = simd * 3000;

	GraphicsCardSupplyDepot depot;
	VirtualMultiArray<float> xVir(n, depot.requestGpus(), 1000, 3, {3,3,3});
	VirtualMultiArray<float> yVir(n, depot.requestGpus(), 1000, 3, { 3,3,3 });
	VirtualMultiArray<float> zVir(n, depot.requestGpus(), 1000, 3, { 3,3,3 });
	VirtualMultiArray<float> vxVir(n, depot.requestGpus(), 1000, 3, { 3,3,3 });
	VirtualMultiArray<float> vyVir(n, depot.requestGpus(), 1000, 3, {3,3,3 });
	VirtualMultiArray<float> vzVir(n, depot.requestGpus(), 1000, 3, {3,3,3 });


	
	mipp::Reg<float> smoothing = 0.0001f;

	// scalar array access
	{
		CpuBenchmarker bench(n*n*sizeof(float)*3,"scalar get");

		#pragma omp parallel for
		for (int i = 0; i < n; i += simd)
		{
			std::vector<float> simdVecX0;
			for (int j = 0; j < simd; j++)
				simdVecX0.push_back(xVir.get(i + j));
			std::initializer_list<float> x0List(simdVecX0.data(), simdVecX0.data() + simd);

			std::vector<float> simdVecY0;
			for (int j = 0; j < simd; j++)
				simdVecY0.push_back(yVir.get(i + j));
			std::initializer_list<float> y0List(simdVecY0.data(), simdVecY0.data() + simd);

			std::vector<float> simdVecZ0;
			for (int j = 0; j < simd; j++)
				simdVecZ0.push_back(zVir.get(i + j));
			std::initializer_list<float> z0List(simdVecZ0.data(), simdVecZ0.data() + simd);

			std::vector<float> simdVecFX0(simd, 0);
			std::initializer_list<float> fx0List(simdVecFX0.data(), simdVecFX0.data() + simd);

			std::vector<float> simdVecFY0(simd, 0);
			std::initializer_list<float> fy0List(simdVecFY0.data(), simdVecFY0.data() + simd);

			std::vector<float> simdVecFZ0(simd, 0);
			std::initializer_list<float> fz0List(simdVecFZ0.data(), simdVecFZ0.data() + simd);


			mipp::Reg<float> x0 = x0List;
			mipp::Reg<float> y0 = y0List;
			mipp::Reg<float> z0 = z0List;

			mipp::Reg<float> fx0 = fx0List;
			mipp::Reg<float> fy0 = fy0List;
			mipp::Reg<float> fz0 = fz0List;

			for (int ii = 0; ii < n; ii += simd)
			{
				std::vector<float> simdVecX;
				for (int j = 0; j < simd; j++)
					simdVecX.push_back(xVir.get(ii + j));
				

				std::vector<float> simdVecY;
				for (int j = 0; j < simd; j++)
					simdVecY.push_back(yVir.get(ii + j));
				

				std::vector<float> simdVecZ;
				for (int j = 0; j < simd; j++)
					simdVecZ.push_back(zVir.get(ii + j));
				
				
				mipp::Reg<float> x = mipp::loadu(simdVecX.data());
				mipp::Reg<float> y = mipp::loadu(simdVecY.data());
				mipp::Reg<float> z = mipp::loadu(simdVecZ.data());

				for (int k = 0; k < simd; k++)
				{
					x = mipp::rrot<float>(x);
					y = mipp::rrot<float>(y);
					z = mipp::rrot<float>(z);
					mipp::Reg<float> dx = x - x0;
					mipp::Reg<float> dy = y - y0;
					mipp::Reg<float> dz = z - z0;

					mipp::Reg<float> smoothed = dx * dx + dy * dy + dz * dz + smoothing;
					mipp::Reg<float> r = mipp::rsqrt(smoothed);

					mipp::Reg<float> r3 = r * r * r;

					fx0 += dx * r3;
					fy0 += dy * r3;
					fz0 += dz * r3;
				}
				
			}

			for (int j = 0; j < simd; j++)
			{
				vxVir.set(i + j, vxVir.get(i + j) + fx0[j]);
				vyVir.set(i + j, vyVir.get(i + j) + fy0[j]);
				vzVir.set(i + j, vzVir.get(i + j) + fz0[j]);
			}

		}
	}


	// bulk array access
	{
		CpuBenchmarker bench(n * n * sizeof(float) * 3, "bulk get");
		const int tileSize = 1000;
		#pragma omp parallel for
		for (int i = 0; i < n; i += simd)
		{			
			std::vector<float> simdVecX0 = xVir.readOnlyGetN(i, simd);
			std::vector<float> simdVecY0 = yVir.readOnlyGetN(i, simd);
			std::vector<float> simdVecZ0 = zVir.readOnlyGetN(i, simd);


			std::vector<float> simdVecFX0(simd,0);
			std::initializer_list<float> fx0List(simdVecFX0.data(), simdVecFX0.data() + simd);

			std::vector<float> simdVecFY0(simd, 0);
			std::initializer_list<float> fy0List(simdVecFY0.data(), simdVecFY0.data() + simd);

			std::vector<float> simdVecFZ0(simd, 0);
			std::initializer_list<float> fz0List(simdVecFZ0.data(), simdVecFZ0.data() + simd);

			mipp::Reg<float> x0 = mipp::loadu(simdVecX0.data());
			mipp::Reg<float> y0 = mipp::loadu(simdVecY0.data());
			mipp::Reg<float> z0 = mipp::loadu(simdVecZ0.data());

			mipp::Reg<float> fx0 = fx0List;
			mipp::Reg<float> fy0 = fy0List;
			mipp::Reg<float> fz0 = fz0List;

			for (int ii = 0; ii < n; ii += tileSize)
			{
				std::vector<float> simdVecX = xVir.readOnlyGetN(ii, tileSize);
				std::vector<float> simdVecY = yVir.readOnlyGetN(ii, tileSize);
				std::vector<float> simdVecZ = zVir.readOnlyGetN(ii, tileSize);
				
				
				for (int ld = 0; ld < tileSize; ld += simd)
				{
					mipp::Reg<float> x = mipp::loadu(simdVecX.data()+ld);
					mipp::Reg<float> y = mipp::loadu(simdVecY.data()+ld);
					mipp::Reg<float> z = mipp::loadu(simdVecZ.data()+ld);

					
					for (int k = 0; k < simd; k++)
					{
						x = mipp::rrot<float>(x);
						y = mipp::rrot<float>(y);
						z = mipp::rrot<float>(z);
						mipp::Reg<float> dx = x - x0;
						mipp::Reg<float> dy = y - y0;
						mipp::Reg<float> dz = z - z0;

						mipp::Reg<float> smoothed = dx * dx + dy * dy + dz * dz + smoothing;
						mipp::Reg<float> r = mipp::rsqrt(smoothed);

						mipp::Reg<float> r3 = r * r * r;

						fx0 += dx * r3;
						fy0 += dy * r3;
						fz0 += dz * r3;
					}
				}
				
			}
			
			for (int j = 0; j < simd; j++)
			{
				vxVir.set(i + j, vxVir.get(i + j) + fx0[j]);
				vyVir.set(i + j, vyVir.get(i + j) + fy0[j]);
				vzVir.set(i + j, vzVir.get(i + j) + fz0[j]);
			}

		}
	}


	// mapped array access
	{
		CpuBenchmarker bench(n * n * sizeof(float) * 3, "mapped access");
		const int tileSize = 1000;
		#pragma omp parallel for
		for (int i = 0; i < n; i += simd)
		{
			std::vector<float> simdVecX0 = xVir.readOnlyGetN(i, simd);
			std::vector<float> simdVecY0 = yVir.readOnlyGetN(i, simd);
			std::vector<float> simdVecZ0 = zVir.readOnlyGetN(i, simd);


			std::vector<float> simdVecFX0(simd, 0);
			std::initializer_list<float> fx0List(simdVecFX0.data(), simdVecFX0.data() + simd);

			std::vector<float> simdVecFY0(simd, 0);
			std::initializer_list<float> fy0List(simdVecFY0.data(), simdVecFY0.data() + simd);

			std::vector<float> simdVecFZ0(simd, 0);
			std::initializer_list<float> fz0List(simdVecFZ0.data(), simdVecFZ0.data() + simd);

			mipp::Reg<float> x0 = mipp::loadu(simdVecX0.data());
			mipp::Reg<float> y0 = mipp::loadu(simdVecY0.data());
			mipp::Reg<float> z0 = mipp::loadu(simdVecZ0.data());

			mipp::Reg<float> fx0 = fx0List;
			mipp::Reg<float> fy0 = fy0List;
			mipp::Reg<float> fz0 = fz0List;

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

								
								for (int k = 0; k < simd; k++)
								{
									x = mipp::rrot<float>(x);
									y = mipp::rrot<float>(y);
									z = mipp::rrot<float>(z);
									const mipp::Reg<float> dx = mipp::sub(x,x0);
									const mipp::Reg<float> dy = mipp::sub(y,y0);
									const mipp::Reg<float> dz = mipp::sub(z,z0);
									const mipp::Reg<float> dx2 = mipp::mul(dx,dx);
									const mipp::Reg<float> dy2 = mipp::mul(dy,dy);
									const mipp::Reg<float> dz2 = mipp::mul(dz,dz);
									const mipp::Reg<float> dxy2 = mipp::add(dx2,dy2);
									const mipp::Reg<float> dz2s = mipp::add(dz2,smoothing);
									const mipp::Reg<float> smoothed = mipp::add(dxy2,dz2s);
									const mipp::Reg<float> r = mipp::rsqrt(smoothed);
									const mipp::Reg<float> r3 = mipp::mul(mipp::mul(r, r), r);

									fx0 = mipp::fmadd(dx, r3, fx0);
									fy0 = mipp::fmadd(dy, r3, fy0);
									fz0 = mipp::fmadd(dz, r3, fz0);
								}
							}
						}, false, true, false);
					}, false, true, false);
				}, false, true, false);

			}

			for (int j = 0; j < simd; j++)
			{
				vxVir.set(i + j, vxVir.get(i + j) + fx0[j]);
				vyVir.set(i + j, vyVir.get(i + j) + fy0[j]);
				vzVir.set(i + j, vzVir.get(i + j) + fz0[j]);
			}

		}
	}

	return 0;
}

```