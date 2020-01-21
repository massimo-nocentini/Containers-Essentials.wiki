According to [Okasaki], a **leftist heap** is a heap-ordered binary tree that satisfy the following:

>**Leftist property**.<br>
The rank of any left child is at least as large as the rank of its right sibling. <br>

The rank of a node is defined to be the length of its *right spine* (i.e., the rightmost path from the node in question to an empty node); a simple consequence of the leftist property is that the right spine of any node is always the shortest path to an empty node.

![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/ordered.png)

With respect to the construction given in [Wikipedia](https://en.wikipedia.org/wiki/Leftist_tree), we reproduce it by adding elements `#(4 8 10 9 1 3 5 6 11)` one at a time from left to right:

|Steps 1, 4 and 7|Steps 2, 5 and 8|Steps 3, 6 and 9|
|:---:|:---:|:---:|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-1.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-2.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-3.png)|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-4.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-5.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-6.png)|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-7.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-8.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-9.png)|


[Okasaki]: https://doi.org/10.1017/CBO9780511530104.004 "[Okasaki, C. (1998). Some Familiar Data Structures in a Functional Setting. In Purely Functional Data Structures (pp. 17-30). Cambridge: Cambridge University Press]"