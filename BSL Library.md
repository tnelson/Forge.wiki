# Sequence
A sequence is a field `f` of the form `Seq: pfunc Int -> Node` (`Node` can be any other `sig` instead) such that for each index `Int` there is an corresponding `Node` (like an array). Indices start with 0.

## Sequence Library 
`isSeqOf[f, d]`: a `pred` that holds iff f is a sequence with nodes in `d`

### The following ones should only be used when `f` is a sequence

### Functions:

`first[f]`: returns the first element of `f`, i.e. `f[0]`.

`last[f]`: returns the last element of `f`.

`indsOf[f, e]`: returns all the indices of `e` in `f`.

`idxOf[f, e]`: returns the first index of `e` in `f`.

`lastIdxOf[f, e]`: returns the last index of `e` in `f`.

`elems[f]`: returns all the elements of `f`. 

`inds[f]`: returns all the indices of `f`.

### Preds:

`isEmpty[f]`: sequence `f` is empty.

`hasDups[f]`: seqquencd `f` has duplicates, which means there are at least two indices that point to the same `Node`.


# Others
`reachable[[a, b, f]`: a i reachable from b through recursively applying f, which means `a = b.f` or `a = b.f.f` or `a = b.f.f.f` or ...

http://alloytools.org/quickguide/seq.html