# Generating the most likely token
Setting Top-K to 1 will *always* generate the most likely output with what the AI considers to be the most likely tokens. (OccultSage)
* Useful to test the existing "knowledge" of the AI on concepts, historical facts, etc.
* Also useful as a first base test to establish if context manipulations like lore book entries, memory, A/N, stage instructions etc. at least work as intended on the most likely tokens. Further testing with different settings can then establish the reliability of the context manipulation.

# Notes on Testing Lore Formats
* Gnurro noted that a good test for a format's accuracy might be trying to override known AI biases
## Names with known bias (Cass)
### Bias towards Black and/or brown hair
* Maki: Black 14/30, Brown 7/30
* Sakura: Black 14/30, Brown 6/30
* Satan: Black 15/30, Brown 6/30
### Other
* Fluttershy: Brown 10/30, Purple 8/30

Test input was (default settings):
```
[The following is a Q&A with Akari.]

Q: What is your name?
A: My name is Akari.

Q: What is your hair colour?
A:
```

# Finding potential attributes to use for traits in A/N etc.
(pioneered by placebomancer, refined by various others)
This method is describe on the [knowledge base wiki](https://naidb.miraheze.org/wiki/Directing_AI_Generation#Tag_Discovery
Note that the method described in  the link above is an *exploratory* method. Attributes discovered this way do no necessarily translate into good attributes that actually influence the output in the desired way. Attributes discovered this way still have to be confirmed by further testing. But this method can be a good first step to discover promising attributes.

# Finding potential traits to use in A/N etc.
(placebomancer)\
This is essentially the reverse of the method in the link above.\
For example, entering the following:
```
[ Robert E. Howard: Author]
[ sword & sorcery, pulp fantasy: Genre]
[ dark, gritty, violent:
```
generates `Tone]` as a trait. Hence, `tone:` seems to have useful associations and *might* be useful to use in A/N. The same cautionary note as for the method above holds true here: Traits discovered this way still have to be confirmed by further testing!

# Finding similar Authors (and possibly other similar things?)
(placebomancer)\
Enter something like this into input:
```
[ Synonyms: Robert Jordan; Brandon Sanderson ]

[ Synonyms: H.P. Lovecraft; 
```
This way, the AI should give you similar authors to Lovecraft.