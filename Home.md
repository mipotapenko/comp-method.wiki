# Introduction

This project was created to implement the formal computational method described in Donald Knuth's book _The Art of Computer Programming_. The description of the method and necessary detail for understanding can be found in section 1.1. In short, a computational method is a mathematically rigorous way to define algorithms grounded in set theory.

This project includes an implementation of a general function f which maps among states of computation with respect to a particular algorithm. The User is to provide the full specification of the algorithm in the form also described in section 1.1 of _The Art of Computer Programming_. In addition a wrapper is provided which interprets two integers m and n into a string encoding and then calculates the GCD(m,n) according to a user provided specification of [Euclid's Algorithm.](https://en.wikipedia.org/wiki/Euclidean_algorithm#:~:text=In%20mathematics%2C%20the%20Euclidean%20algorithm,them%20both%20without%20a%20remainder.)

# Euclid's Algorithm Example

Below is my first attempt at specifying Euclid's Algorithm using this model of computation and some evidence that it properly works

**Input**

    alg = 
    {  
        {0, "ab", "", 1, 2},     
        {1, "", "c", 0, 0},    
        {2, "b", "a", 2, 3},    
        {3, "c", "b", 3, 4},
        {4, "a", "c", 4, 5},
        {5, "c", "c", 6, 8},
        {6, "b", "a", 6, 7},
        {7, "c", "b", 7, 0}
    };

    mList = RandomInteger[{1, 10^3}, 20];
    nList = RandomInteger[{1, 10^3}, 20];
    
    myResult = MapThread[euclidsAlg[#1, #2, alg] &, {mList, nList}];
    truth = MapThread[GCD[#1, #2] &, {mList, nList}];
    Print["{m, n} pairs:", Transpose@{mList, nList}]
    Print["GCDs found by alg: ", myResult];
    Print["True GCDs: ", myResult];

**Output**

    {m, n} pairs:{{854,886},{364,276},{172,219},{624,263},{407,664},{706,241},{72,790},{568,729},{422,994},{75,289}}
    GCDs found by alg: {2,4,1,1,1,1,2,1,2,1}
    True GCDs: {2,4,1,1,1,1,2,1,2,1}


The simplest formulation of Euclid's algorithm is given by Knuth in the answer to exercise 8. Once one takes into account that the order of (m,n) is irrelevant for Euclid's algorithm then my first try is easily reduced to the simplest answer.

**Input**

    algKnuth = 
    {
       {0, "ab", "", 1, 2},
       {1, "", "c", 0, 0},
       {2, "a", "b", 2, 3},
       {3, "c", "a", 3, 4},
       {4, "b", "b", 0, 5}
    };
    
    myResult = MapThread[euclidsAlg[#1, #2, algKnuth] &, {mList, nList}];
    Print["GCDs found by alg: ", myResult];

**Output**

    {m, n} pairs:{{854,886},{364,276},{172,219},{624,263},{407,664},{706,241},{72,790},{568,729},{422,994},{75,289}}
    GCDs found by alg: {2,4,1,1,1,1,2,1,2,1}