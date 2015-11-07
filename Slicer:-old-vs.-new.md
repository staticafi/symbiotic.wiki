### Old and new slicer comparsion

We compared the slicers (release 3.0.1) on benchmarks from sv-comp (https://github.com/dbeyer/sv-benchmarks, revision fcb5ce1). The code was linked with lib.bc as in normal symbiotic runs (actually, we just ran symbiotic without symbolic execution). Following numbers are for runs with no optimizations (measured data can be found at the end of this document):

slicer     | succ | timeout (60s) | error
-----------|------|---------------|----
new slicer | 5121 |     314       | 648
old slicer | 4869 |    1211       | 3

In this measurement is the new slicer 8.43 times faster on average than the old one (on benchmarks that both slicers sliced in 60 seconds, i. e. [timeouts and errors excluded](../times-no-optimizations.txt))


***

The data from measurements are here:

* [no code optimizations, all data](../raw-data-no-optimizations.txt)
* [no code optimizations, without timeouts and errors (subset of all data)](../times-no-optimizations.txt)

