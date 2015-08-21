## A basic example: Game of Life

In this example we will implement in PSkel the [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life). The Game of Life is a cellular automaton that simulates a very basic artificial life, besides also representing a very basic cellular computation model.

At each step in time, the following transitions occur:
* Any live cell with fewer than two live neighbors dies, as if caused by under-population.
* Any live cell with two or three live neighbors lives on to the next generation.
* Any live cell with more than three live neighbors dies, as if by overcrowding.
* Any dead cell with exactly three live neighbors becomes a live cell, as if by reproduction.

In the following sections we describe the implementation using PSkel.

### The basic data structure

The basic data structure for representing the data that will be processed in parallel are: Array, Array2D, Array3D.

The following line creates an Array2D, a 2-dimensional array of size (width,height).
```C++
Array2D<int> inputGrid(width,height);
```

We can access any element of the array by using its indexes, for example, we can zero a given entry in the array
```C++
inputGrid(heightIndex, widthIndex) = 0;
```
or read the value from a given entry
```C++
int value = inputGrid(heightIndex, widthIndex);
```
### Defining the stencil computation

The current version of PSkel expects the used to implement a prototype function offered by the framework, a function called stencilKernel, inside the PSkel namespace.

For this example, the stencilKernel executes a single iteration of the Game of Life simulation, for a given input element index, namely, h and w. The kernel computes the next state (live or dead) for the given input cell based on the state of its neighbors.

```C++
namespace PSkel{
        __parallel__ void stencilKernel(Array2D<int> input,Array2D<int> output,Mask2D<int> mask,int null, size_t h, size_t w){
                int neighbors=0;
                for(int z=0;z<mask.size;z++){
                        neighbors += mask.get(z,input,h,w);
                }
                output(h,w) = ((neighbors==3 || (input(h,w)==1 && neighbors==2))?1:0);
        }
}
```

### The neighborhood mask

The neighborhood mask represents the offsets for acessing each element of the neighborhood for a central (also known as seed) element. For the Game of Life simulation, we use the [Moore neighborhood](https://en.wikipedia.org/wiki/Moore_neighborhood) with eight neighboors (i.e., range one).

<img src="http://comcute.eti.pg.gda.pl/wp-content/uploads/2012/12/image9_1.png" alt="Moore neighborhood" style="width: 50px;"/>

The Moore neighborhood of range one has eight neighbors in total, similar to the concept of 8-connected neighbors in computer graphics. The following code creates a 2-dimensional mask with eight elements (index from 0 to 7), defining the vertical and horizontal displacement required for accessing each neighbor for a given input cell.
```C++
Mask2D<int> mask(8);
mask.set(0,-1,-1);      mask.set(1,-1,0);       mask.set(2,-1,1);
mask.set(3,0,-1);                               mask.set(4,0,1);
mask.set(5,1,-1);       mask.set(6,1,0);        mask.set(7,1,1);
```

### Running the stencil computation on GPU

The runIterativeAutoGPU funcion calls the stencilKernel on GPU for a given number of iterations, handling most part of the execution environment, including handling input data which is larger than the GPU's memory size, data transfer and synchronization.

### The complete game of life application implemented using PSkel

```C++
#include <stdio.h>

#include "../include/PSkel.h"

using namespace PSkel;

namespace PSkel{
        __parallel__ void stencilKernel(Array2D<int> input,Array2D<int> output,Mask2D<int> mask,int null, size_t h, size_t w){
                int neighbors=0;
                for(int z=0;z<mask.size;z++){
                        neighbors += mask.get(z,input,h,w);
                }
                output(h,w) = ((neighbors==3 || (input(h,w)==1 && neighbors==2))?1:0);
        }
}

int main(int argc, char **argv){
        int width,height,iterations;
        if(argc != 4){
                printf("Wrong number of parameters.\n");
                printf("Usage: gol WIDTH HEIGHT ITERATIONS\n");
                exit(-1);
        }

        width = atoi (argv[1]);
        height = atoi (argv[2]);
        iterations = atoi (argv[3]);

        Array2D<int> inputGrid(width,height);
        Array2D<int> outputGrid(width,height);

        Mask2D<int> mask(8);
        mask.set(0,-1,-1);      mask.set(1,-1,0);       mask.set(2,-1,1);
        mask.set(3,0,-1);                               mask.set(4,0,1);
        mask.set(5,1,-1);       mask.set(6,1,0);        mask.set(7,1,1);

        srand(123456789);
        for(int h=0;h<height;h++) {
                for(int w=0;w<width;w++) {
                        inputGrid(h,w) = rand()%2;
                }
        }

        Stencil2D<Array2D<int>, Mask2D<int>, int> stencil(inputGrid, outputGrid, mask, 0);

        stencil.runIterativeAutoGPU(iterations);

        inputGrid.hostFree();
        outputGrid.hostFree();
        return 0;
}
```


### Compiling the source code for GPU

In order to compile the Game of Life application, you must use the NVIDIA C Compiler (nvcc) in addition to: OpenMP, [GAlib](http://lancet.mit.edu/ga/) (Library of Genetic Algorithms).

A very basic compilation command should look like the following:
```
nvcc gol.cu -o gol -Xcompiler -fopenmp -lcuda -lga
```