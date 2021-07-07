# Generating the most likely tokens
Setting Top-K to 1 will *always* generate the most likely output with what the AI considers to be the most likely tokens. (OccultSage)
* Useful to test the existing "knowledge" of the AI on concepts, historical facts, etc.
* Also useful as a first base test to establish if context manipulations like lore book entries, memory, A/N, stage instructions etc. at least work as intended on the most likely tokens. Further testing with different settings can then establish the reliability of the context manipulation.

# Gold standard for testing impacts of context manipulation or generation settings on output
(TravelingRobot)\
The top-k = 1 method is good to get a first grasp on what your context manipulation does and can be conducted relatively quickly. Unfortunately, this method is quite far removed from conditions in actual play (i.e. ecological validity is low). 

Getting results that are closer to actual use cases does require:
<ol type="a">
<li>sampling of outputs (since realistic outputs vary randomly)</li>
<li>testing under a wide variety of contexts (to understand how specific findings are to certain conditions)</li>
<li>a valid and reliable measure of story quality (or whatever your target variable is you want to affect)</li>
</ol>
a) and b) take time, work and patience. c) is something we currently simply do not have available.

That being said, *if* you can find the time to do sampling, this should be the best we can do *for now* to avoid falling into confirmation bias when testing:
1. Generate your outputs under the testing conditions you want to compare (remember to have a control condition!). Try not to look at the outputs and record all outputs in excel under one column (or google sheets or similar). For each output, record under what conditions you collected these in  another column
2. When you are finished collecting your outputs (more is better, aim for 20 per testing condition at least!), **hide** the cell with the info with the conditions from view.
3. Rate each output on story quality (or whatever your target variable is you want to affect) from 1 to 5 in another column.
4. Unhide the cell with info on collection conditions
5. Have Excel compute the average rating per condition
6. Do a simple t-test for independent samples (possible in excel or in an online tool) to see if the differences in quality are due to chance or significant. If you are not sure how to do this just hit me up on discord with your data and I can do that for you (my discord ID is in the footer, I need the columns with the conditions and ratings)
7. If you are able to repeat for different types of context, then hit me up with the results so I can run a regression to see if different contexts changes things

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