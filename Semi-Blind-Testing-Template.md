* You want to find out which preset is the best for _you_?
* You would like to know whether the [attribute-style](https://rentry.co/lorebook-guide#attribute-style) is more effective for the lorebook than [prose](https://rentry.co/lorebook-guide#normal-sentence)?
* You wish to test if you prefer Krake or Euterpe?

We humans have an unconscious tendency to judge things in a way that supports our prior beliefs (aka [confirmation bias](https://en.wikipedia.org/wiki/Confirmation_bias)). This makes it tricky to compare anything related to text gen (methods, models, presets etc.) without falling prey to the various types of [observer bias](https://en.wikipedia.org/wiki/Observer_bias).

One method to avoid those tendencies is to rate outputs from different test conditions (for example, outputs from different models) so that
1. You do not know from what test condition the output originates
2. You rate enough outputs that you have sufficient _statistical proof_ to be sure that any difference that you see between test conditions is not just due to chance.

To make this possible for people with no or minimal statistical education, I created a Google Sheets template that automatizes parts of this process for you:

[**NAI Semi-Blind Testing Template**](https://docs.google.com/spreadsheets/d/1Y1f9J1Wj-PLYDfpvmq2LozHlhNhkWTXsKHWRUXGo3O0/edit?usp=sharing)

# How To Use The Semi-Blind Template
## 1. Plan Your Study
### a) Decide On Test Conditions & Measure
First, you want to decide what test conditions you want to actually compare and what you want to test. Be clear about your _test conditions_ and the _rating_ you would like to compare those on.

Example:

_Do I like the **Output Quality** of **Krake** better than **Euterpe**?_

### b) Decide On Standardized Test Procedure
You also should be clear of the _standardized test procedure_ that you intend to use. How will you generate the output that you want to rate? The procedure for this should be the same for all test conditions (differing only in the aspects that define the test condition).

Example:

_I will provide only an ATTG of `[ Genre: fantasy ]` in memory in an otherwise empty prompt. For each output, I will do 3 generations with an output length of 600 characters for Krake and Euterpe using their respective default preset. I will later rate these outputs on output quality from 1 to 5._

### c) Decide On Your Significance Level And Statistical Power
Decide on your what? Okay, those are statistical concepts, sorry about those. If you would rather not think too hard on those, I recommend just going with significance level = .1 and power = .8 and move on to d).

If you are interested in more details, click below
<details>
<summary>Details on significance level and power.</summary>
Okay, so later you will be testing if any difference you found could represent something real or if is probably just due to chance. Significance settles your criteria for this testing.

Significance level denotes the amount of proof you want to have for a difference before you assume it is something "real" and just not due to chance. In dubio pro… no difference. Unless we have _significant_ proof that there is a difference, we will assume that anything we found was just due to random variation of the AI. When do we have significant proof? Well, that is determined by the significance level (duh). The _lower_ the significance level, the _more_ proof we need for a difference until we assume it represents something beyond pure chance.

0.05 is a level commonly used in many fields of science. But for our purposes that might be a bit overkill in most cases.

0.1 is what I would recommend for applied low-stakes situations like NAI, where occasionally being wrong isn't super bad. You'll sometimes think you have found a difference when there actually isn't one, but it will only happen 1 out of 10 times.

Technically speaking, the significance level is what frequency of doing a Type I error you are okay with. Type I error means you are assuming that a result is due to a real effect when there actually isn't one. With a significance level of 0.1 you accept a chance of 10% of thinking you found a difference even though there really isn't one, and you are just looking at pure randomness.

Power determines your ability to find a difference, if there actually is one. It is the opposite of a type II error. Type II error means erroneously assuming there is _no_ effect when there actually is one. ([This](https://learning.eupati.eu/pluginfile.php/673/mod_book/chapter/388/eupati-types1-2-errors.png) is a nice illustration of type 1 versus type 2).

A Power of 0.8 is commonly used in many scientific fields. It means you have a chance of 80% to find an effect if there actually is one.
</details>

### d) Decide On Sample Size
You want to decide _beforehand_ how many outputs you want to collect and rate. To make an informed guess here, you need to consider the size of difference you would like to be able to detect, your significance level, your power, and the number of test conditions you would like to compare. If you are fine with only detecting large differences and potentially missing smaller ones, you can use the following table as a rough guideline and move on:

Test conditions | Outputs per condition (MINIMUM!)
-|-
2 | 21 (42 total)
3 | 31 (93 total)
4 | 36 (144 total)
5 | 40 (200 total)

_(This gives a sufficient sample size for detecting a large effect with sig. level = .1, power = .8 even when correcting for multiple testing with [Bonferroni](https://en.wikipedia.org/wiki/Bonferroni_correction))_

If you want more details on how to plan your sample size, click below.

<details>
<summary>Details on determining sample size</summary>

The table above gives the minimum sample size for detecting a large difference with significance level = .1 and power = .8. _Large_ difference refers to what would be considered a large effect in the behavioral sciences (like psychology). I have no clue if that type of difference would actually be "large" in effect for _AI text gen_. It might end up meaning "massive" or "just about noticeable in everyday use". But since probably nobody really knows, it is the best educated guess I can make. I suspect that "small" differences will mostly not be noticeable in practice and "medium" might not be super relevant either, but I might be wrong.

_Anyway_, below are more tables with the minimum number of required outputs for different effect sizes. You'll notice that for detecting smaller or medium differences, you will need _considerably_ more ratings. But maybe we'll get there one day if different people share their data, and we combine things…:

#### Significance Level = .1 & Power = .8

Test conditions | Small difference | Medium difference | Large difference
-|-|-|-
2 | 325 (650 total) | 53 (106 total) | 21 (42 total)
3 | 465 (1395 total) | 76 (228 total) | 31 (93 total)
4 | 548 (2192 total) | 89 (356 total) | 36 (144 total)
5 | 614 (2456 total) | 100 (500 total) | 40 (200 total)

#### Significance Level = .05 & Power = .8

Test conditions | Small difference | Medium difference | Large difference
-|-|-|-
2 | 412 (824 total) | 67 (134 total) | 27 (54 total)
3 | 548 (1644 total) | 89 (267 total) | 36 (108 total)
4 | 641 (2564 total) | 105 (420 total) | 42 (168 total)
5 | 700 (3500 total) | 114 (570 total) | 46 (230 total)

Too lazy to do more of those right now, but if you are interested in any other combination of significance level and power, just let me know via discord (my user ID is in the footer).
</details>

## 2. Collect & Record Outputs
Time to collect them outputs! Go make a copy of the template, so you can edit it, and start generating some outputs. Outputs can be generated manually or with [`nrt`](https://github.com/wbrown/novelai-research-tool). Record each output in tab `1 - Collect Outputs`. Note down the test condition for each output and copy-paste the output itself.

**Careful when pasting in the actual output!** If you paste directly into the cell, line breaks will be interpreted as belonging to the next cell, which is bad.

![image](https://user-images.githubusercontent.com/7428876/199864775-d0f45464-7f0e-47b4-9e63-438e3fa4d8d7.png)\
_Don't do this!_

Instead, paste it into the upper edit window, where line breaks are allowed.

![image](https://user-images.githubusercontent.com/7428876/199865054-130f5544-a4e3-4b6d-b41b-c8fe52e0225e.png)\
_Here is where you want to paste._

Try not to read the output you are copy-pasting. You don't want to know what conditions each output comes from, remember?

You are done with this step when you have recorded your previously determined number of outputs.

## 3. Rate Outputs
Move on to the tab `2 - Rate Outputs`. You will see all outputs shuffled. The condition for each output is hidden now, so unless you have outstanding memory, you mostly shouldn't know what output comes from where. Start rating each output on the measure you are interested in. A rating of 1 to 5 usually has enough resolution, but you can use whatever range of scores you like. 

You are done with this step once you have rated all your outputs

## 4. Test For Differences
Time for tab `3 - Results`.

Change the significance level if you want something else than 0.1. 

This tab allows up to 3 tests, if you want more just write down the value under `p` and redo the steps for the remaining tests.

For each test you want to do, pick the conditions you would like to compare with the dropdown under `Categories to compare`.

If you are only doing one single comparison between two testing condition, that is it – read the result under `Conclusion`. This will tell you which condition had the higher scores, if this difference is likely due to chance or might actually represent something real, and how big that effect is.

If you are doing more than one comparison, there are a few extra steps. Note down the values that appear under `p` for each test. Then head over to [this link](https://www.sdmproject.com/utilities/?%20show=FDR). Fill in your p-values and hit calculate.\
![image](https://user-images.githubusercontent.com/7428876/199866579-d8e4683b-646e-4fe5-8cdd-7d40ac6f5291.png)

Below the input field, you will see 'corrected probabilities'. Note those down. Head back to the sheet and fill those in into the field for `corrected p`. _Now_ you can read the results under `Conclusion`. 

Congrats! You ran a semi-blinded study and applied statistical analysis on the data. Only thing left to do is heading over to the NAI discord and reporting your results in #community-research.