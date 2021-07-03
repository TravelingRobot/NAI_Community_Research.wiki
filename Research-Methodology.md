# Notes on Testing Lore Formats
* Gnurro noted that a good test for a format's accuracy is trying to override known AI biases
## Names with known bias (Cass)
### Bias towards Black and/or brown hair
* Akari: Black 10/30, Brown 7/30
* Maki: Black 14/30, Brown 7/30
* Sakura: Black 14/30, Brown 6/30
* Ryusei: Black 13/30, Brown 7/30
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

# Generating the most likely token
Setting Top-K to 1 will *always* generate the most likely output with what the AI considers to be the most likely tokens. (OccultSage)
* Useful to test the existing "knowledge" of the AI on concepts, historical facts, etc.
* Also useful as a first base test to establish if context manipulations like lore book entries, memory, A/N, stage instructions etc. at least work as intended on the most likely tokens. Further testing with different settings can then establish the reliability of the context manipulation.