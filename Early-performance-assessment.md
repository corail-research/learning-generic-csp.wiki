 This document outlines early performance evaluations for one instance of the aircraft scheduling problem. The instance is `AircraftLanding-table-airland01_mc22`, taken from XCSP3 miniCSP track, 2022 edition.

## Base representation
For this problem, all of the 45 extension constraints from the first block contained around 200,000 tuples of 2 variables, for a total of 9,111,790 total tuples (!). Each of these constraints took around 3 seconds to process. Some refactoring might reduce the total size of this....

For the second block, every intension constraint contained around 450 tuples of 3 elements for a total of 4589 tuples. Each of these constraints took around 5 ms to process.

## Condensed representation
To prevent the explosion of nodes, we tried a new representation. It is best described by an example:
* We have the following tuples for integer variables (x, y)
* (1, 2)
* (1, 3)
* (1, 4)
* (1, 5)
* (1, 6)
* (1, 7)
* (1, 8)
* (1, 9)
In the base representation, this leads to 8 tuples -containing 3 nodes each. However, if we see the combination operator -the one that combines a variable with a domain value- as combining using a cartesian product, we could represent this with only one tuple. This tuple node would be connected to one combination node for x and 1 and another, for y combined with 2, 3, 4, 5, 6, 7, 8 and 9.

To come back to the example described above, this would reduce the total amount of tuples from 9,111,790 to 19,738. 

