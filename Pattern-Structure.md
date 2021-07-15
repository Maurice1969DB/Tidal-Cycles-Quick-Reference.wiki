# Patterns

## Mini Notation

`"e1 e2 e3 ... "` defines mini notation pattern. `"cp bd cp arpy"`

### Pattern Grouping
`"e1 [e2 e3] e4 ... "` groups a pattern as one beat. `"cp [bd cp] arpy"`

### Combining two patterns on structure

`p1 |> p2` is structure from the left, values from the right

`p1 <| p2` is values from the left, structure from the right

`p1 |< p2` is structure from the left, values from the left

`p1 >| p2` is structure from the right, values from the right

`p1 |<| p2` is values from the right, structure from both sides

`p1 |>| p2` is values from the left, structure from both sides


### Combining two patterns with arithmetic

`p1 |+| p2` adds two patterns. Takes structure from both patterns. `n "2 3" |+| n "4 5 6"` gives `"6 [7 8] 9"

`p1 |*| p2` multiplies two patterns

`p1 |-| p2` subtracts two patterns

`p1 |/| p2` divides two patterns

`p1 |%| p2` modulo two patterns

Also `|+` , `+|` , ... etc. exist for taking structure from the left or from the right pattern and taking the values from the right or values from the left respectively. 


### Concatenating two patterns

`cat [ p1, p2 ]` concatenates two patterns with no altering in both cycle lengths.

`fastcat [ p1, p2 ]` concatenates two patterns but places them in one cycle.

`timeCat [ (l1,p1), (l2,p2) ]` same as fastcat but with a relative size parameter for the cycle length.

`randcat[ p1, p2 ]` same as cat  






 