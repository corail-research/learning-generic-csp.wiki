 This document outlines early performance evaluations for one instance of the aircraft scheduling problem. The instance is `AircraftLanding-table-airland01_mc22`, taken from XCSP3 miniCSP track, 2022 edition.

For this problem, all of the 45 extension constraints from the first block contained around 200,000 tuples of 2 variables, for a total of 9,111,790 total tuples (!). Each of these constraints took around 3 seconds to process. Some refactoring might reduce the total size of this....

For the second block, every intension constraint contained around 450 tuples of 3 elements for a total of 4589 tuples. Each of these constraints took around 5 ms to process.