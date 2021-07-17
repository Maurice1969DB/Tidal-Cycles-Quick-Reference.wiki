# Pattern Structure

A pattern is a sequence of events that is repeated after the last event in the pattern. The sequence becomes therefore infinite in length.
To create music, time is an essential parameter. In Tidal Cycles, time is measured in cycles.
A cycle is a unit of time and the sequence is therefore grouped into cycles of equal time. The pattern and cycle do no have to be mapped one-to-one.  Each cycle can contain a different number of events, so the duration of an event in one cycle can change. 

The **pattern** can be regarded as the composition **outside-time** and **cycles** are used to place the composition **inside-time**. (After Xenakis).

To place a pattern inside-time, the so-called mini-notation can be used. 

## Mini Notation

The Mini Notation is written between `" "`.

`"e1 e2 e3 ... "` creates a pattern and is connected to one cycle, e.g. `"cp bd cp arpy"`

### Pattern Grouping
`"e1 [e2 e3] e4 ... "` groups elements as it is one element. The division of the cycle is changed by one.   E.g. `"cp [bd cp] arpy"`

### Combining two patterns based on structure

`p1 |> p2` is structure from the left, values from the right

`p1 <| p2` is values from the left, structure from the right

`p1 |< p2` is structure from the left, values from the left

`p1 >| p2` is structure from the right, values from the right

`p1 |>| p2` is values from the right, structure from both sides.  Structures are laid on top of each other to create the resulting pattern.

`p1 |<| p2` is values from the left, structure from both sides


### Combining two patterns with arithmetic

`p1 |+| p2` adds two patterns. Takes structure from both patterns. `n "2 3" |+| n "4 5 6"` gives `"6 [7 8] 9"`

`p1 |*| p2` multiplies two patterns

`p1 |-| p2` subtracts two patterns

`p1 |/| p2` divides two patterns

`p1 |%| p2` modulo two patterns

Also `|+` , `+|` , ... etc. exist for taking structure from the left or from the right cycle and taking the values from the right or values from the left respectively. 


### Concatenating patterns

`cat [ p1, p2, ... ]` concatenates patterns with no change in cycles. 

`fastcat [ p1, p2, ... ]` concatenates pattern fitting into one cycle.

`timecat [ (l1,p1), (l2,p2), ... ]` same as fastcat but with a relative size parameter for the portion of the cycle.

`randcat [ p1, p2, ... ]` picks a pattern randomly and then another, with no change in cycle length.


`append (p1) (p2)`  plays two patterns alternately each cycle.

`fastappend (p1) (p2)` same as `append` but squashed into one cycle.

`wedge (l) (p1) (p2)` `l` part of pattern `p1` and `1-l` part of pattern `p2`, fitted into one cycle.

`brak p` creates a kind of break-beat every other cycle.
`brak "e1 e2 e3 e4" == cat ["e1 e2 e3 e4" ,"~ ~ e1 e2 e3 e4 ~ ~"]`






 