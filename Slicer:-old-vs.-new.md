WARNING: THE DATA ARE OUTDATED

-----------------------------------------------

### Old and new slicer comparsion

We compared the slicers (release 3.0.1) on benchmarks from sv-comp (https://github.com/dbeyer/sv-benchmarks, revision fcb5ce1). The code was linked with lib.bc as in normal symbiotic runs (actually, we just ran symbiotic without symbolic execution). Following numbers are for runs with no optimizations performed on the code before slicing (measured data can be found at the end of this document):

slicer     | succ | timeout (60s) | error
-----------|------|---------------|----
new slicer | 4016 |     314       | 647
old slicer | 3853 |    1211       | 3

In this measurement is the new slicer 8.43 times faster on average than the old one (on benchmarks that both slicers sliced in 60 seconds, i. e. [timeouts and errors excluded](https://github.com/staticafi/symbiotic/wiki/times-no-optimizations.txt)). The new slicer sliced away around 20% of nodes on average from a dependence graph.

Unfortunately, there are some issues in measuring number of instructions sliced away by the old slicer at the moment. These numbers will be measured in the future.

Running optimizations before slicing can have positive effect on the number of sliced nodes. We ran CFG simplification and interprocedural constant propagation on code before slicing and we got following numbers:

TABLE TO BE DONE

New slicer sliced away on average 41% of nodes from dependence graph

***

The data from measurements are here:

* [no code optimizations, all data](https://github.com/staticafi/symbiotic/wiki/raw-data-no-optimizations.txt)
* [no code optimizations, without timeouts and errors (subset of all data)](https://github.com/staticafi/symbiotic/wiki/times-no-optimizations.txt)
* [no code optimizations, nodes sliced (new slicer)](https://github.com/staticafi/symbiotic/wiki/sliced-new-no-optimizations.txt)
* [code optimized, nodes sliced (new slicer)](https://github.com/staticafi/symbiotic/wiki/sliced-new.txt)

