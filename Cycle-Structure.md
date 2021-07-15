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

`cat [ p1, p2, ... ]` concatenates cycles with no altering in both cycle lengths.

`fastcat [ p1, p2, ... ]` concatenates patterns but places them in one cycle.

`timeCat [ (l1,p1), (l2,p2), ... ]` same as fastcat but with a relative size parameter for the cycle length.

`randcat [ p1, p2, ... ]` picks a pattern randomly and then another.  !! It is not a concatenating assembled from patterns at random and then played as a loop but just picking patterns at random from a list.  Do not understand the name 'randcat' for that.

`append (p1) (p2)`  plays two patterns where the cycles alternate.

`fastAppend (p1) (p2)` same as `append` but squashed into one cycle.

`wedge (l) (p1) (p2)` `l` part of the cycle by p1 and `1-l` part of the cycle by `p2`.

`brak p`   creates a kind of break-beat pattern every other cycle.  "e1 e2 e3 e4" -> "~ ~ e1 e2 e3 e4 ~ ~" 






 