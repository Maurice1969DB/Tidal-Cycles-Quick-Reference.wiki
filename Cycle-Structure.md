# Cycles

## Mini Notation

`"e1 e2 e3 ... "` defines mini notation cycle. `"cp bd cp arpy"`

### Cycle Grouping
`"e1 [e2 e3] e4 ... "` groups a cycle in one beat. `"cp [bd cp] arpy"`

### Combining two cycles based on structure

`c1 |> c2` is structure from the left, values from the right

`c1 <| c2` is values from the left, structure from the right

`c1 |< c2` is structure from the left, values from the left

`c1 >| c2` is structure from the right, values from the right

`c1 |<| c2` is values from the right, structure from both sides

`c1 |>| c2` is values from the left, structure from both sides


### Combining two patterns with arithmetic

`c1 |+| c2` adds two cycles. Takes structure from both cycles. `n "2 3" |+| n "4 5 6"` gives `"6 [7 8] 9"

`c1 |*| c2` multiplies two cycles

`c1 |-| c2` subtracts two cycles

`c1 |/| c2` divides two cycles

`c1 |%| c2` modulo two cycles

Also `|+` , `+|` , ... etc. exist for taking structure from the left or from the right cycle and taking the values from the right or values from the left respectively. 


### Concatenating patterns

`cat [ c1, c2, ... ]` concatenates cycles adding up the cycle lengths.

`fastcat [ c1, c2, ... ]` concatenates cycles fitting to one cycle.

`timeCat [ (l1,c1), (l2,c2), ... ]` same as fastcat but with a relative size parameter for the cycle length.

`randcat [ c1, c2, ... ]` picks a cycle randomly and then another. 

#### I do not see the difference between `cat` and `append` right now... Only the number of parameters.

`append (c1) (c2)`  plays two cycles alternately.

`fastAppend (c1) (c2)` same as `append` but squashed into one cycle.

`wedge (l) (c1) (c2)` `l` part of cycle c1 and `1-l` part of cycle `p2`.

`brak c`   creates a kind of break-beat every other cycle.  `brak "e1 e2 e3 e4" == cat ["e1 e2 e3 e4" ,"~ ~ e1 e2 e3 e4 ~ ~"]`






 