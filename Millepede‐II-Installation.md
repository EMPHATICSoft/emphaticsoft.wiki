Thomas has provided an excellent summary of Millepede-II (MP2) in the **____MILLEPEDE-II____** page. Further instructions can also be found in the manual here: https://www.desy.de/~kleinwrt/MP2/doc/html/draftman_page.html. This tutorial will show how I have gotten Millepede-II to work within EMPHATICSoft, and I will try not to be too repetitive in the process.

---------
Building MP2 externally
---------

1. In the same directory as EMPHATICSoft, build MP2 like so:

```git clone --depth 1 --branch V04-17-05 \ https://gitlab.desy.de/claus.kleinwort/millepede-ii.git target```

2. Create Pede executable (in target directory):

```make pede```

3. Optionally check the installation by running the simple test case:

```./pede -t```

More information can be found here: https://www.desy.de/~kleinwrt/MP2/doc/html/index.html 

In order to get MP2 to work with my binary files, I had to change the buffer size in Mille.h in line 70:

```enum {[myBufferSize] = 5000};```

where I changed it to 50,000. To rebuild MP2, run the following commands in the `target` directory:

```make clean```

```make all```

---------
Referencing MP2 in EMPHATICSoft
---------

In an EMPHATICSoft module, add

```
#include "[path to Mille.h]"
#include "[path to Mille.cc]"
```

to the header. As an example, please refer to `Alignment/SingleTrackAlignment_module.cc`. 

---------
Using MP2 to make mille files
---------

This section focuses on creating _mille_ files.

It is first important to define the parametrization for using MP2. A set of local measured data, _p<sub>i</sub>_, is described by a function _f(x<sub>i</sub>,<b><i>q</i></b>)_. The data depend on a small amount of local parameters, _q_. The quantity _x<sub>i</sub>_ is the coordinate of the measured value _y<sub>i</sub>_, where _f(x<sub>i</sub>,<b><i>q</i></b>)_ depends on this value.  The local parameters are valid for a specific group of measurements, otherwise called the “local-fit object.” For alignment of the SSDs in EMPHATIC, this can be a set of hits belonging to a single track. 

The Mille constructor can be found in Mille.cc

```Mille(const char *outFileName, bool asBinary = true, bool writeZero = false);```

It takes at least one argument, which determines the name of the output file. Two other arguments are available for debugging. When the `asBinary` argument is false, a text file is written instead of a binary file. Note that this file is not readable by pede. When the `writeZero` argument is true, the non-zero derivatives are not suppressed in the output. 

The user has to provide the following data for each single measurement:

```
n_lc : The number of local parameters
Der_lc (n_lc) Array of local derivatives: derivatives with respect to the local parameters
n_gl : The number of global parameters
Der_gl (n_gl) Array of global derivatives: derivatives with respect to the global parameters
Label (n_gl) Array of unique parameter labels 
z : residual of the measurement (measured value - predicted value)
sigma : Error of the measurement
```

The Mille object has several member functions:

```
void mille(int NLC, const float *derLc, int NGL, const float *derGl,
           const int *label, float rMeas, float sigma);
void special(int nSpecial, const float *floatings, const int *integers);
void end();
void kill();
```

Once `mille` is called for all measured data points in a local-fit object, the function `end` must be called in order to write the record. The buffer content is written to the output file with the record. In order to not use the data for the local-fit object, the function `kill` can be used. The buffer content is reset and the data from previous mille calls are removed. Special data, which involved additional floating-point and integer data, can be added to the local-fit object with the function `special`. Where `nSpecial` is the number of special data, `floatings` is an array of float data, and `integers` is an array of integer data. These arrays are the same size (`nSpecial`). Special data are apparently not used in MP2 at the moment.

The Mille object should be either deleted or go out of scope after the last processed record in order to close the output file. 

---------
Writing a steering file
---------





