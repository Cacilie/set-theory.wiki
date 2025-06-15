WIP
---

## What is it?

`array_set notation` is a proposed way to represents sets using the array objects.

E.g.

`∅ = []`

`{} = []`

`{ 1 } = [ 1 ]`

`{ 1, 2 } = [ 1, 2 ]`

`{ 1, {2} } = [ 1, [2] ]`

`{ (1, 2) } = [ (1, 2) ] *where (1, 2) is an OrderedPair`


## How to represent an empty set in `array_set notation`

In `array_set notation`, `[]` is equal to `new Set(null; Set(0){};`

So we an say that

`[ [] ]` is equal to `new Set( new Set(null) )` which is:

`Set(1){ Set(0) {} }`

### Why?


> Never write {∅} for the empty set. This set has an element in it. (Michael L. O'Leary, p. 146)

So if we shouldn't use {∅} for the empty set, then we shouldn't use [null] for the same in Array Set notation.



***
**Reference**

* O'Leary, Michael. (2015) A First Course in Mathematical Logic and Set Theory. Wiley.


