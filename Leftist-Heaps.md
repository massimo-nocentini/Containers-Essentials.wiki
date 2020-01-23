According to [Okasaki], a **leftist heap** is a heap-ordered binary tree that satisfies the following

>**Leftist property**.<br>
The rank of any left child is at least as large as the rank of its right sibling. <br>

The rank of a node is defined to be the length of its *right spine* (i.e., the rightmost path from the node in question to an empty node); a simple consequence of the leftist property is that the right spine of any node is always the shortest path to an empty node.

We represent a leftist heap with the usual representation of binary trees attaching to each node ▢ the corresponding *rank* value `r` as ▢<sub>(`r`)</sub>; in particular, the empty heap uses the • symbol and looks like
<div align="center">
<img src="https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/empty.png"/>
</div>

# Implementation

The hierarchical structure of the required classes is
```
DoubleLink
  LeftistHeap
    LeftistHeapEmpty
    LeftistHeapNode
```
inheriting from `DoubleLink` because it encodes the basic blocks (namely `previousLink`, `nextLink` and `value`) to represent binary trees already. Moreover, `LeftistHeap` also provides accessors for the instance variable `rank`.

The API is described in the following sections, where each one of them describes a message that a `LeftistHeap` object understands.

## `add:`

```smalltalk
LeftistHeap>>add: anObject
	^ self mergeHeapNode: (LeftistHeap leaf: anObject)
```

## `merge:`

```smalltalk
LeftistHeapEmpty>>merge: aLeftistHeap
	^ aLeftistHeap

LeftistHeapNode>>merge: aLeftistHeap
	^ aLeftistHeap mergeHeapNode: self
```

where the dispatched message `mergeHeapNode:` reads as follows

```smalltalk
LeftistHeapEmpty>>mergeHeapNode: aNode
	^ aNode

LeftistHeapNode>>mergeHeapNode: aNode
	| w |
	w := aNode value.
	^ value <= w
		ifTrue: [ self
				insert: value
				left: previousLink
				right: (nextLink mergeHeapNode: aNode) ]
		ifFalse: [ self
				insert: w
				left: aNode previousLink
				right: (aNode nextLink mergeHeapNode: self) ]
```
the latter message relies on the following auxiliaries
```smalltalk
LeftistHeapNode>>insert: aValue left: leftHeap right: rightHeap
	| v w heap |
	v := leftHeap rank.
	w := rightHeap rank.
	heap := self class new
		value: aValue;
		yourself.
	(self isRank: v lessThan: w)
		ifTrue: [ heap
				rank: v + 1;
				previousLink: rightHeap;
				nextLink: leftHeap ]
		ifFalse: [ heap
				rank: w + 1;
				previousLink: leftHeap;
				nextLink: rightHeap ].
	^ heap

LeftistHeapNode>>isRank: i lessThan: j
	^ i < j
```

## `min`

```smalltalk
LeftistHeapEmpty>>min
	CollectionIsEmpty signal

LeftistHeapNode>>min
	^ self value
```

## `pop`

```smalltalk
LeftistHeapEmpty>>pop
	CollectionIsEmpty signal

LeftistHeapNode>>pop
	^ previousLink merge: nextLink
```

## `isEmpty`

```smalltalk
LeftistHeapEmpty>>isEmpty
	^ true

LeftistHeapNode>>isEmpty
	^ false
```

## `asLeftishHeap`

```smalltalk
SequenceableCollection>>asLeftishHeap
	^ LeftistHeap forSequenceableCollection: self

ArrayedCollection>>asLeftishHeap
	^ LeftistHeap forArrayedCollection: self
```
where the two class messages look like
```smalltalk
LeftistHeap class>>forSequenceableCollection: aCollection
	^ aCollection inject: self empty into: #add:

LeftistHeap class>>forArrayedCollection: aCollection from: low to: high
	^ aCollection bisect: #merge: baseBlock: [ :each | self leaf: each ]
```

that lies on the bisect folding coded in

```smalltalk
ArrayedCollection>>bisect: mergeBlock from: low to: high baseBlock: baseBlock
	| diff |
	diff := high - low.
	^ diff = 0
		ifTrue: [ baseBlock value: (self at: high)	"Because `high` equals `low`." ]
		ifFalse: [ | middle left right |
			middle := diff // 2 + low.
			left := self
				bisect: mergeBlock
				from: low
				to: middle
				baseBlock: baseBlock.
			right := self
				bisect: mergeBlock
				from: middle + 1
				to: high
				baseBlock: baseBlock.
			mergeBlock value: left value: right ]
```

## `empty`

```smalltalk
LeftistHeap class>>empty
	^ LeftistHeapEmpty new
		rank: 0;
		yourself
```

## `leaf:`

```smalltalk
LeftistHeap class>>leaf: anObject
	^ LeftistHeapNode new
		rank: 1;
		value: anObject;
		previousLink: self empty;
		nextLink: self empty;
		yourself
```

# Examples

## Wikipedia

With respect to the construction given in [Wikipedia](https://en.wikipedia.org/wiki/Leftist_tree), we reproduce it by adding elements `#(4 8 10 9 1 3 5 6 11)` one at a time from left to right:

|Steps 1, 4 and 7|Steps 2, 5 and 8|Steps 3, 6 and 9|
|:---:|:---:|:---:|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-1.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-2.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-3.png)|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-4.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-5.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-6.png)|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-7.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-8.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-add-9.png)|

Of course, we can go backwards and empty it by repeat sending the `pop` message:

|Steps 1, 4 and 7|Steps 2, 5 and 8|Steps 3, 6 and 9|
|:---:|:---:|:---:|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-8.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-7.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-6.png)|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-5.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-4.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-3.png)|
|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-2.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-1.png)|![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-pop-0.png)|

We can also insert the same elements according to bisection folding to obtain the heap

![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/wikipedia-bisect.png)

## A more complex example

On one hand, inserting 40 *already sorted* elements, namely the interval `(1 to: 40)`, into a leftist heap produces the following representation:

![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/sorted.png)

On the other hand, inserting the same element in reversed order produces:

![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/reversed.png)

Finally, shuffling the 40 elements and inserting them produces:

![](https://github.com/massimo-nocentini/dsst/blob/master/images/leftist-heaps/shuffled.png)

[Okasaki]: https://doi.org/10.1017/CBO9780511530104.004 "[Okasaki, C. (1998). Some Familiar Data Structures in a Functional Setting. In Purely Functional Data Structures (pp. 17-30). Cambridge: Cambridge University Press]"