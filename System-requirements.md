* At least one **graphics card** that supprots **OpenCL 1.2** and has a dedicated VRAM. Any combo including Nvdiai+Amd should work.

* C++17 compiler option enabled (g++ compiler)

* Some RAM that can hold active pages
* * total number of active pages = (number of active pages per gpu instance) * (number of gpus) * (4 instances per gpu) * (page size) * sizeof(your_object)
* * if you have 10 gpus, page size=1024, active pages per instance = 100, object size = 100 bytes, then 409MB of RAM will be used 
* * VRAM usage only changes by number of elements of array (100M elements * 100 bytes per object = 10GB)
* * Equally distributed between graphics cards

