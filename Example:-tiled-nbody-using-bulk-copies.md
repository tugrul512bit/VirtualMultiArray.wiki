In this sample code, an (extremely) unoptimized nbody force calculation bandwidth is compared to a tiled version which uses readOnlyGetN() and writeOnlySetN() methods, then they are compared to mapped access performance. Same virtual array object is shared between all nbody class instances.

```cpp

#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"
#include "PcieBandwidthBenchmarker.h"

// testing
#include <iostream>
#include "omp.h"

// this example is not meant for performance but simplicity
// only for benchmarking bandwidth under multi-threaded access using different access methods
// that's why AOS is chosen instead of SOA data. SOA with aligned buffers would work much better for avx/sse & tiling

struct Force
{
	float x,y,z;
	Force():x(0),y(0),z(0){}
};
struct Particle
{
	float x,y,z;
	float vx,vy,vz;
	float m;
	Particle():x(0),y(0),z(0),vx(0),vy(0),vz(0),m(1){}
	void computeForce(const Particle & p, Force & f)
	{
		float dx = x - p.x;
		float dy = y - p.y;
		float dz = z - p.z;
		float mm = m * p.m;
		float r = 1.0f/sqrtf(dx*dx+dy*dy+dz*dz+0.001f);
		float rm = r*r*r*mm;
		f.x+= dx * rm;
		f.y+= dy * rm;
		f.z+= dz * rm;
	}
};



struct Nbody
{
public:
	Nbody():n(0){}
	Nbody(const int nP):n(nP){}
	Nbody(const int nP, VirtualMultiArray<Particle> particles, VirtualMultiArray<Force> forces):n(nP),vmaParticle(particles),vmaForce(forces){}
	void compute()
	{
		#pragma omp parallel for schedule(guided)
		for(int i=0;i<n;i++)
		{
			auto pi = vmaParticle.get(i);
			Force force;
			for(int j=0;j<n;j++)
			{
				auto pj = vmaParticle.get(j);
				pi.computeForce(pj,force);
			}
			vmaForce.set(i,force);
		}
	}


	int n;
	VirtualMultiArray<Particle> vmaParticle;
	VirtualMultiArray<Force> vmaForce;
};

// an optimized implementation
struct NbodyTiling
{
public:
	NbodyTiling():n(0){}
	NbodyTiling(const int nP):n(nP){}
	NbodyTiling(const int nP, VirtualMultiArray<Particle> particles, VirtualMultiArray<Force> forces):n(nP),vmaParticle(particles),vmaForce(forces){}
	void compute()
	{
		#pragma omp parallel for schedule(guided)
		for(int i=0;i<n;i+=100)
		{
			// bulk read
			auto pi = vmaParticle.readOnlyGetN(i,100);
			std::vector<Force> forceVec(100);
			Force * const __restrict__ force = forceVec.data();
			for(int j=0;j<n;j+=500)
			{
				// tiling 100x500
				// bulk read
				auto pj = vmaParticle.readOnlyGetN(j,500);

				#pragma omp declare reduction( + : Force : omp_out.x += omp_in.x, omp_out.y += omp_in.y, omp_out.z += omp_in.z )

				#pragma omp simd reduction(+:force[:100])
				for(int ii=0;ii<100;ii++)
				{
					for(int jj=0;jj<500;jj++)
					{
						pi[ii].computeForce(pj[jj],force[ii]);
					}
				}
			}
			vmaForce.writeOnlySetN(i,forceVec);
		}
	}

	int n;
	VirtualMultiArray<Particle> vmaParticle;
	VirtualMultiArray<Force> vmaForce;
};


// an optimized implementation
struct NbodyTilingMapped
{
public:
	NbodyTilingMapped():n(0){}
	NbodyTilingMapped(const int nP):n(nP){}
	NbodyTilingMapped(const int nP, VirtualMultiArray<Particle> particles, VirtualMultiArray<Force> forces):n(nP),vmaParticle(particles),vmaForce(forces){}
	void compute()
	{
		#pragma omp parallel for schedule(guided)
		for(int i=0;i<n;i+=100)
		{
			// bulk read
			auto pi = vmaParticle.readOnlyGetN(i,100);
			std::vector<Force> forceVec(100);
			Force * const __restrict__ force = forceVec.data();
			for(int j=0;j<n;j+=500)
			{
				// tiling 100x500
				// mapped read
				vmaParticle.mappedReadWriteAccess(j,500,[&](Particle * tmpBuffer){

					Particle * __restrict__ pj = tmpBuffer + j;
					#pragma omp declare reduction( + : Force : omp_out.x += omp_in.x, omp_out.y += omp_in.y, omp_out.z += omp_in.z )

					#pragma omp simd reduction(+:force[:100])
					for(int ii=0;ii<100;ii++)
					{
						for(int jj=0;jj<500;jj++)
						{
							pi[ii].computeForce(pj[jj],force[ii]);
						}
					}


				},true,true,false);


			}
			vmaForce.writeOnlySetN(i,forceVec);
		}
	}


	void computeUserPtr()
	{
		#pragma omp parallel for schedule(guided)
		for(int i=0;i<n;i+=100)
		{
			std::unique_ptr<Particle []> userPtr = std::make_unique<Particle []>(500);

			// bulk read
			auto pi = vmaParticle.readOnlyGetN(i,100);
			std::vector<Force> forceVec(100);
			Force * const __restrict__ force = forceVec.data();
			for(int j=0;j<n;j+=500)
			{
				// tiling 100x500
				// mapped read
				vmaParticle.mappedReadWriteAccess(j,500,[&](Particle * tmpBuffer){

					Particle * __restrict__ pj = tmpBuffer + j;
					#pragma omp declare reduction( + : Force : omp_out.x += omp_in.x, omp_out.y += omp_in.y, omp_out.z += omp_in.z )

					#pragma omp simd reduction(+:force[:100])
					for(int ii=0;ii<100;ii++)
					{
						for(int jj=0;jj<500;jj++)
						{
							pi[ii].computeForce(pj[jj],force[ii]);
						}
					}
				},true,true,false,userPtr.get() /*   no allocation here, only data copying between pages and userPtr    */);
			}

			vmaForce.writeOnlySetN(i,forceVec);
		}
	}

	int n;
	VirtualMultiArray<Particle> vmaParticle;
	VirtualMultiArray<Force> vmaForce;
};

int main(int argC, char ** argV)
{
	const size_t n = 3500;
	std::cout<<"Preparing virtual array..."<<std::endl;
	Nbody nbody(n);
	NbodyTiling optimizedNbody(n);
	NbodyTilingMapped optimizedMappedNbody(n);
	{
		const size_t pageSize=35;
		const std::vector<int> gpuMultipliers = PcieBandwidthBenchmarker().bestBandwidth(5);
		const int maxActivePagesPerGpu = 3;

		GraphicsCardSupplyDepot depot;
		VirtualMultiArray<Particle> arrParticle(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu,gpuMultipliers);
		VirtualMultiArray<Force> arrForce(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu,gpuMultipliers);

		nbody.vmaParticle=arrParticle;
		nbody.vmaForce=arrForce;

		optimizedNbody.vmaParticle=arrParticle;
		optimizedNbody.vmaForce=arrForce;

		optimizedMappedNbody.vmaParticle = arrParticle;
		optimizedMappedNbody.vmaForce = arrForce;
	}
	// now both nbody structs are sharing same data space with the other
        // and original arrParticle/arrForce can be safely destructed; depot also can be destructed


	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"benchmarking bandwidth (scalar get-set)"<<std::endl;
	std::chrono::milliseconds t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	nbody.compute();
	std::chrono::milliseconds t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	double timing1 = t2.count()-t1.count();
	std::cout<<(timing1)<<"ms"<<std::endl;
	std::cout<<(sizeof(Particle)*(size_t)n)*n/(timing1/1000.0)/1000000.0<<" MB/s bandwidth"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;

	std::cout<<std::endl<<std::endl;

	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"50x benchmarking bandwidth (tiling with bulk get-set)"<<std::endl;
	t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	for(int i=0;i<50;i++)
		optimizedNbody.compute();
	t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	double timing2 = (t2.count()-t1.count())/50.0;
	std::cout<<(timing2)<<"ms"<<std::endl;
	std::cout<<(sizeof(Particle)*(size_t)n)*n/((timing2)/1000.0)/1000000.0<<" MB/s bandwidth"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"Tiling vs unoptimized: "<<(timing1/timing2)<<"x reading bandwidth speedup"<<std::endl;

	std::cout<<std::endl<<std::endl;

	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"50x benchmarking bandwidth (tiling with mapped access)"<<std::endl;
	t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	for(int i=0;i<50;i++)
		optimizedMappedNbody.compute();
	t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	double timing3 = (t2.count()-t1.count())/50.0;
	std::cout<<(timing3)<<"ms"<<std::endl;
	std::cout<<(sizeof(Particle)*(size_t)n)*n/((timing3)/1000.0)/1000000.0<<" MB/s bandwidth"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"Mapped access vs bulk read/write: "<<(timing2/timing3)<<"x reading bandwidth speedup"<<std::endl;

	std::cout<<std::endl<<std::endl;

	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"50x benchmarking bandwidth (tiling with mapped access with user-pointer)"<<std::endl;
	t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	for(int i=0;i<50;i++)
		optimizedMappedNbody.computeUserPtr();
	t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
	double timing4 = (t2.count()-t1.count())/50.0;
	std::cout<<(timing4)<<"ms"<<std::endl;
	std::cout<<(sizeof(Particle)*(size_t)n)*n/((timing4)/1000.0)/1000000.0<<" MB/s bandwidth"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"#################################################"<<std::endl;
	std::cout<<"Mapped access with user-pointer vs Mapped access: "<<(timing3/timing4)<<"x reading bandwidth speedup"<<std::endl;

	return 0;
}

```

output on development computer:

```
Preparing virtual array...
#################################################
#################################################
benchmarking bandwidth (scalar get-set)
1759ms
194.997 MB/s bandwidth
#################################################
#################################################


#################################################
#################################################
50x benchmarking bandwidth (tiling with bulk get-set)
70.42ms
4870.78 MB/s bandwidth
#################################################
#################################################
Tiling vs unoptimized: 24.9787x reading bandwidth speedup


#################################################
#################################################
50x benchmarking bandwidth (tiling with mapped access)
68.14ms
5033.75 MB/s bandwidth
#################################################
#################################################
Mapped access vs bulk read/write: 1.03346x reading bandwidth speedup


#################################################
#################################################
50x benchmarking bandwidth (tiling with mapped access with user-pointer)
66.88ms
5128.59 MB/s bandwidth
#################################################
#################################################
Mapped access with user-pointer vs Mapped access: 1.01884x reading bandwidth speedup
```