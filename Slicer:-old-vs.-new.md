### Old and new slicer comparsion

We compared the slicers (release 3.0.1) on benchmarks from sv-comp (https://github.com/dbeyer/sv-benchmarks, revision fcb5ce1). The code was linked with lib.bc as in normal symbiotic runs (actually, we just ran symbiotic without symbolic execution). Following numbers are for runs with no optimizations:

slicer     | succ | timeout (60s) | error
-----------|------|---------------|----
new slicer | 5121 |     314       | 648
old slicer | 4869 |    1211       | 3

On benchmarks that both slicers sliced in 60 seconds ([raw data](../times-no-optimizations.txt)) is the new slicer 8.43 times faster on average than the old one.

Unfortunately, there are some issues getting how many code was sliced away, so these numbers are to be specified later, in next benchmarking.