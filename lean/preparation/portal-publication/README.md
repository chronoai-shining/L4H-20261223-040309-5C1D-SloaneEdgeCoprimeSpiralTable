# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The first ten thousand entries and central square of Sloane’s spiral with coprime side neighbours

## Original statement

    Start at the origin of the square lattice and write $1$. Move one step east, one south, two west, two north, three east, three south, and continue clockwise. Turn right after each run and use each successive positive run length twice. At every new cell write the least positive integer that has not appeared and is coprime to each number in an already filled cell sharing an edge with it. Read the labels in order of placement.
    
    The first $10000$ terms equal the second column of Reinhard Zumkeller’s table in OEIS A257340. The central $9\times9$ square has the labels in his diagram, read from north to south and from west to east within a row. The first eleven terms are $1$ through $11$ in order. The next five are $13,12,17,15,14$. The last term of the table is $9908$.
    
    The statement stores the table in one hundred rows of one hundred entries each. Read three letters per entry in base $52$, most significant digit first. Uppercase A through Z represent zero through twenty-five, and lowercase a through z represent twenty-six through fifty-one. For example, AAB represents one.

## Source or original work

    N. J. A. Sloane supplied the initial list. Jon E. Schoenfield extended it in revision seven. Reinhard Zumkeller supplied the table and central diagram in revisions nine and ten.

## Definitions and assumptions

    The positive coordinate directions are east and north. Neighbours share a side. Contact at a corner imposes no condition. The centre is term one and has internal index zero.
