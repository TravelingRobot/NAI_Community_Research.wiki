A few methods I use to construct the ATTG for the memory field.

ATTG is short for `[ Author: ; Title: ; Tags: ; Genre: ]`. If you are not familiar with ATTG, I recommend you first read the [memory guide by pume_](https://rentry.org/memory-guide) (pume_ calls ATTG 'Tags') and then come back here.

# Title Case Or lowercase?

# Should This Go Into `Tags:` Or `Genre:`?
Occasionally, it can be unclear, if a keyword belongs in `Tags:` or in `Genre`. In that case, token probabilities can usually help.

Say you are unsure where to put `superheroes`. This is how to figure it out:

0. (Optional:
1. Pump up the bias for `superheroes`. (so that it shows in the probability viewer)