```alloy
#lang forge/bsl

sig Key {} 

sig TIME {
    next: lone TIME
}

sig Room {
    keys: pfunc Int -> Key, 
    currentKey: pfunc TIME -> Key
}
```

Sigs are the basic building block of any model in Forge. They are like objects. 
Here, we decalre `TIME` as a sig, with field `next`, which points to a `lone TIME`. The `lone` keyword here means that the `next` field of each atom (like an instance) of `TIME` is either zero (in which case it is similar to a field being Null) or one atom of `TIME`. Similarly, a field could be defined as `one`, which means that field of each atom will always be one atom of the specified sig.
The `keys` field of `Room` has more columns, and is declared as a `pfunc`, which is short for partial function. This means that this field is a partial function from `Int` (a built-in sig) to `Key`. This means that for each atom `r` of `Room`, each atom `i` of `Int`, `r.keys[i]` maps to zero or one atom of `Key`. Similarly, a `func` field would always maps to one atom of the specified sig. In this specified example, we would like the field `keys` to be a sequence. Please refer to the BSL library page for how this could be done.



