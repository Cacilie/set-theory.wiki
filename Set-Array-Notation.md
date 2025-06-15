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

As exposed on the book "A First Course in Mathematical Logic and Set Theory" by [Michael L. O'Leary](https://learning.oreilly.com/search/?query=author%3A%22Michael%20L.%20O%27Leary%22&sort=relevance&highlight=true) (Wiley September 2015)

> Never write {∅} for the empty set. This set has an element in it. (page 146. Chapter 3. Set Theory)

So if we shouldn't use {∅} for the empty set, then we shouldn't use [null] for the same in Array Set notation.


