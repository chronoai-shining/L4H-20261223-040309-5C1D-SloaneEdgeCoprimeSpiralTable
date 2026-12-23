# The first ten thousand entries and central square of Sloane’s spiral with coprime side neighbours

## Original statement

Start at the origin of the square lattice and write $1$. Move one step east, one south, two west, two north, three east, three south, and continue clockwise. Turn right after each run and use each successive positive run length twice. At every new cell write the least positive integer that has not appeared and is coprime to each number in an already filled cell sharing an edge with it. Read the labels in order of placement.

The first $10000$ terms equal the second column of Reinhard Zumkeller’s table in OEIS A257340. The central $9\times9$ square has the labels in his diagram, read from north to south and from west to east within a row. The first eleven terms are $1$ through $11$ in order. The next five are $13,12,17,15,14$. The last term of the table is $9908$.

The statement stores the table in one hundred rows of one hundred entries each. Read three letters per entry in base $52$, most significant digit first. Uppercase A through Z represent zero through twenty-five, and lowercase a through z represent twenty-six through fifty-one. For example, AAB represents one.

## Source or original work

N. J. A. Sloane supplied the initial list. Jon E. Schoenfield extended it in revision seven. Reinhard Zumkeller supplied the table and central diagram in revisions nine and ten.

## Definitions and assumptions

The positive coordinate directions are east and north. Neighbours share a side. Contact at a corner imposes no condition. The centre is term one and has internal index zero.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Does every positive integer occur in the clockwise square spiral with coprime edge neighbours?

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A257/A257340.seq

Paper 6b2b34d85291bc5a93a93387 / 3 / root

SHA-256: 95025a6c9abd754c7718e42b473a26f5a8994a211dc311aacf63d3b1117503f3

OEIS A257340, revision 17, lines two to six, eight to thirty, thirty-four to thirty-six, initial values, extended table and square diagram

%S A257340 1,2,3,4,5,6,7,8,9,10,11,13,12,17,15,14,19,16,23,18,25,22,21,20,27,26,
%T A257340 29,24,31,35,32,37,28,41,33,34,39,40,43,30,47,36,49,38,45,44,51,46,53,
%U A257340 42,55,48,59,50,57,61,52,63,58,65,54,67,69,56,71,62,73
%N A257340 Arrange numbers in a single clockwise spiral so that each number is relatively prime to its four (N,S,E,W) neighbors.
%C A257340 Start with 1; always choose smallest number which has not yet appeared.
%C A257340 It is conjectured that every number appears.
%H A257340 Reinhard Zumkeller, <a href="/A257340/b257340.txt">Table of n, a(n) for n = 1..10000</a>
%e A257340 .     |     -4 | -3 | -2 | -1 |  0 | +1 | +2 | +3 | +4 | +5
%e A257340 .  ---+--------+----+----+----+----+----+----+----+----+----
%e A257340 .     |
%e A257340 .     |   +------------------------------------------------
%e A257340 .  +4 |   | 83   68   75   74   81   70   87   76   85  ...
%e A257340 .  ---+   |    +---------------------------------------+
%e A257340 .  +3 |   | 66 | 49   38   45   44   51   46   53   42 |
%e A257340 .  ---+   |    |    +-----------------------------+    |
%e A257340 .  +2 |   | 79 | 36 | 25   22   21   20   27   26 | 55 |
%e A257340 .  ---+   |    |    |    +-------------------+    |    |
%e A257340 .  +1 |   | 64 | 47 | 18 |  7    8    9   10 | 29 | 48 |
%e A257340 .  ---+   |    |    |    |    +---------+    |    |    |
%e A257340 .   0 |   | 77 | 30 | 23 |  6 |  1    2 | 11 | 24 | 59 |
%e A257340 .  ---+   |    |    |    |    +----o    |    |    |    |
%e A257340 .  -1 |   | 60 | 43 | 16 |  5    4    3 | 13 | 31 | 50 |
%e A257340 .  ---+   |    |    |    +--------------+    |    |    |
%e A257340 .  -2 |   | 73 | 40 | 19   14   15   17   12 | 35 | 57 |
%e A257340 .  ---+   |    |    +------------------------+    |    |
%e A257340 .  -3 |   | 62 | 39   34   33   41   28   37   32 | 61 |
%e A257340 .  ---+   |    +----------------------------------+    |
%e A257340 .  -4 |   | 71   56   69   67   54   65   58   63   52 |
%e A257340 .  ---+   +--------------------------------------------+
%e A257340 .
%Y A257340 Cf. A064413, A257321-A257339.
%K A257340 nonn
%O A257340 1,2
%A A257340 _N. J. A. Sloane_, Apr 21 2015
%E A257340 More terms from _Jon E. Schoenfield_, Apr 23 2015
