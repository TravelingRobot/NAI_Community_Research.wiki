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

# Finding potential attributes to use for A/N etc.
(pioneered by placebomancer, refined by various others)
This method is describe on the [knowledge base wiki](https://naidb.miraheze.org/wiki/Directing_AI_Generation#Tag_Discovery