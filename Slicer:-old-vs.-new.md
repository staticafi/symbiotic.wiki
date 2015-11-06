### Old and new slicer comparsion

We compared the slicers (release 3.0.1) on benchmarks from sv-comp (https://github.com/dbeyer/sv-benchmarks, revision fcb5ce1). The code was not optimized in any way, it was linked with lib.bc as in normal symbiotic runs. Here are some numbers:

slicer     | succ | timeout (60s) | error
-----------|------|---------------|----
new slicer | 5121 | 314 | 648
old slicer | | |

Unfortunately, there are some issues getting how many code was sliced away, so these numbers are to be specified later, in next benchmarking.