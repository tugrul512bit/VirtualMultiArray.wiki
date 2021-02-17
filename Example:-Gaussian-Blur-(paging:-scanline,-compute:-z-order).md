Mandelbrot set: https://medium.com/farouk-ounanes-home-on-the-internet/mandelbrot-set-in-c-from-scratch-c7ad6a1bf2d9

Blur algorithm: https://www.geeksforgeeks.org/gaussian-filter-generation-c/

Recursive Z-order pattern: https://stackoverflow.com/questions/19214368/given-a-2d-array-convert-to-z-order

Paging: every page contains 4 rows of pixels

Computing: pixel indexing is in z-order

```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"


// testing
#include <iostream>
#include <fstream>
#include <complex>
#include <omp.h>

#ifndef M_PI
#define M_PI (3.14159265359)
#endif

class Color
{
public:
	Color(){val=0; }
	Color(int v){val=v;}
	int val;
};

const int width  = 1024;
const int height = 1024;

int value ( int x, int y)  {std::complex<float> point((float)x/width-1.5, (float)y/height-0.5);std::complex<float> z(0, 0);
    unsigned int nb_iter = 0;
    while (abs (z) < 2 && nb_iter <= 34) {
           z = z * z + point;
           nb_iter++;
    }
    if (nb_iter < 34) return (255*nb_iter)/33;
    else return 0;
}

void filterCreation(double GKernel[][5])
{
    // intialising standard deviation to 1.0
    double sigma = 1.0;
    double r, s = 2.0 * sigma * sigma;

    // sum is for normalization
    double sum = 0.0;

    // generating 5x5 kernel
    for (int x = -2; x <= 2; x++) {
        for (int y = -2; y <= 2; y++) {
            r = sqrt(x * x + y * y);
            GKernel[x + 2][y + 2] = (exp(-(r * r) / s)) / (M_PI * s);
            sum += GKernel[x + 2][y + 2];
        }
    }

    // normalising the Kernel
    for (int i = 0; i < 5; ++i)
        for (int j = 0; j < 5; ++j)
            GKernel[i][j] /= sum;
}

void zorder(const int * source, int y0, int x0, int size,
            int * target, const int N, int * counter)
{

    if (size == 1) {

        target[(*counter)++]=source[y0*N+x0];
    } else {

        int h = size/2;
        zorder(source, y0,   x0,   h, target,N,counter);
        zorder(source, y0,   x0+h, h, target,N,counter);
        zorder(source, y0+h, x0,   h, target,N,counter);
        zorder(source, y0+h, x0+h, h, target,N,counter);
    }
}

int main(int argC, char ** argV)
{
	GraphicsCardSupplyDepot depot;

	// n needs to be integer multiple of pageSize !!!!
	const size_t n = width*height;
	const size_t pageSize=width*4;
	const int maxActivePagesPerGpu = 25;

	VirtualMultiArray<Color> img(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);
	VirtualMultiArray<Color> img2(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);
	std::cout<<"Starting cpu-compute on gpu-array"<<std::endl;

    #pragma omp parallel for num_threads(8) shared(img)
	for (int i = 0; i < width; i++) {
	    for (int j = 0; j < height; j++)  {
		 img.set(j+i*width,Color(value(i, j)));
	    }
        }

	std::cout<<"mandelbrot compute finished. starting gaussian blur."<<std::endl;

    double gKernel[5][5];
    filterCreation(gKernel);
    int counter = 0;
	    std::vector<int> order,zOrder;
	    int ct=0;
	    for(int i=0;i<width;i++)
	    	for(int ii=0;ii<width;ii++)
	    	{
	    		order.push_back(ct);
	    		ct++;
	    		zOrder.push_back(0);
	    	}

	zorder(order.data(), 0, 0, width, zOrder.data(),width,&counter);


    // 2x blur
    std::chrono::milliseconds t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());

		#pragma omp parallel for num_threads(8)
		for(int i=0;i<n;i++)
		{
			auto center = img.get(zOrder[i]);
			float v = 0;
			for(int iy=-2;iy<=2;iy++)
				for(int ix=-2;ix<=2;ix++)
				{
					if(zOrder[i]+ix+iy*width>=0 && zOrder[i]+ix+iy*width<n)
					{
						auto neighbor = img.get(zOrder[i]+ix+iy*width);
						v+=neighbor.val * gKernel[ix+2][iy+2];
					}
				}
			center.val=v;
			img2.set(zOrder[i],center);
		}

		#pragma omp parallel for num_threads(8)
		for(int i=0;i<n;i++)
		{
			auto center = img2.get(zOrder[i]);
			float v = 0;
			for(int iy=-2;iy<=2;iy++)
				for(int ix=-2;ix<=2;ix++)
				{
					if(zOrder[i]+ix+iy*width>=0 && zOrder[i]+ix+iy*width<n)
					{
						auto neighbor = img2.get(zOrder[i]+ix+iy*width);
						v+=neighbor.val * gKernel[ix+2][iy+2];
					}
				}
			center.val=v;
			img.set(zOrder[i],center);
		}
    std::chrono::milliseconds t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
    std::cout<<((width*height*54.0*sizeof(Color))/((t2.count()-t1.count())/1000.0))/1000000.0<<"MB/s pixel bandwidth."<<std::endl;
    std::cout<<"blur complete. writing to file."<<std::endl;

	std::ofstream my_Image ("mandelbrot.ppm");
	if (my_Image.is_open ()) {
	     my_Image << "P3\n" << width << " " << height << " 255\n";
	     for (int i = 0; i < width; i++) {
	          for (int j = 0; j < height; j++)  {
	               int val = img.get(j+i*width).val;
	               my_Image << val<< ' ' << 0 << ' ' << 0 << "\n";
	          }
	     }
	     my_Image.close();
	}
	else std::cout << "Could not open the file";
	std::cout<<"File saved"<<std::endl;
	return 0;
}

```

