# Sound and patterns

Creating sound in Tidal Cycles is done by defining a track which contains a sequence of instructions how to produce the sound.
There are some preset names for tracks `d1 ... d16`, but it is possible to give them a custom name with e.g. `p "nice-track"` or `p 123`
To apply a sound to the track a `$` (apply operator) is used. It is followed by a function that can produce the sounds. 
The `sound` or `s` is a function that takes a sequence of sound names and creates a so called **pattern** from it. 

`d1 $ sound "cp bd"`

The pattern created by `"cp bd"` will be repeated infinitely in time. But how is time defined in Tidal Cycles?

# Cycles

To place the pattern in time, the so called **cycles** are used. In Tidal Cycles a cycle is often intrinsically coupled to a pattern. 
A cycle has a fixed duration and the position of the sounds within a pattern will relatively scale to the duration of a cycle.

`d1 $ sound "cp bd"`

`d1 $ sound "cp bd cp bd"` will sound twice as fast, because there are more sounds in one cycle.

# Control or value operator `#` 

Each sound in the pattern takes parameters. The `sound` function takes a sequence of names as parameters and also plays that sound. The `note` function takes a sequence of note names. 

`d1 $ note "c d e"` this produces only a pattern of note names, because there is no sound connected to this pattern.

`d1 $ note "c d e" # s "arpy supermandolin superpiano"` plays each note with another sound. They are now connected by the `#`-operator.

The `#` operator regards both the patterns as if they are the same structure. So `"c d e"` and `"arpy supermandolin superpiano"` are connected.

`d1 $ note "c d e" # s "arpy superpiano"`

Both components are describing the same pattern. So `c` is played by `arpy`, `d` is played also by `arpy` because the sound `arpy` occupies the first half of the pattern and note `d` starts at one third of the pattern, still inside the `arpy` sound.

`d1 $ note "c d" # s "arpy supermandolin superpiano"` Here `superpiano` is never played because there is no note that starts within the duration of that sound.




# Pattern Structure
 
The **pattern** can be regarded as the composition **outside-time** and **cycles** are used to place the composition **inside-time**. (After Xenakis).

To place a pattern inside-time, the so-called mini-notation can be used. 
Mini-notation is especially designed with live-coding in mind. In one go, a pattern of sounds is placed into a time structure.
This has advantages, but also disadvantages.

## Mini Notation

The Mini Notation is written between `" "`.

`"e1 e2 e3 ... "` creates a pattern and is connected to one cycle, e.g. `s "cp bd cp arpy"`

### Pattern Grouping
`"e1 [e2 e3] e4 ... "` groups elements as it is one element. The division of the cycle is changed by one.   E.g. `s "cp [bd cp] arpy"`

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

`timecat [ (l1,p1), (l2,p2), ... ]` same as fastcat but with a relative duration parameter for the portion of the cycle.

`randcat [ p1, p2, ... ]` picks a pattern randomly and then another, with no change in cycle length.

`append (p1) (p2)`  plays two patterns alternately each cycle.

`fastappend (p1) (p2)` same as `append` but squashed into one cycle.

`wedge (l) (p1) (p2)` `l` part of pattern `p1` and `1-l` part of pattern `p2`, fitted into one cycle.

`brak p` creates a kind of break-beat every other cycle.
`brak "e1 e2 e3 e4" == cat ["e1 e2 e3 e4" ,"~ ~ e1 e2 e3 e4 ~ ~"]`












 