* You want to find out which preset is the best for _you_?
* You would like to know whether the [attribute-format] is more effective for the lorebook than prose?
* You wish to test if you prefer Krake or Euterpe?

We humans have a unconscious tendency to judge things in a way that supports our prior beliefs (aka [confirmation bias])(https://en.wikipedia.org/wiki/Confirmation_bias). This makes it tricky to compare anything related to text gen (methods, models, etc) without falling prey to the various types of [observer bias](https://en.wikipedia.org/wiki/Observer_bias).

One method to avoid those tendencies is to rate outputs from different test conditions (for example outputs from different models) so that
1. You do not know from what test condition the output originates
2. You rate enough outputs that you have sufficient _statistical proof_ to be sure that any difference that you see between test conditions is not just due to chance.

To make this possible for people with minimal statistical education, I created a Google Sheets template that automatizes parts of this process for you:

[**NAI Semi-Blind Testing Template**](https://docs.google.com/spreadsheets/d/1Y1f9J1Wj-PLYDfpvmq2LozHlhNhkWTXsKHWRUXGo3O0/edit?usp=sharing)

# How To Use The Semi-Blind Template
## 1. Plan Your Study
### a) Decide On Test Conditions & Measure
First you want to decide what test conditions you want to actually compare and what you want to test. Be clear about your _test conditions_ and the _rating_ you want to compare those on.

Example:

_Do I like the **Output Quality** of **Krake** better than **Euterpe**?_

### b) Decide On Standardized Test Procedure
You also want to be clear of the _standardized test procedure_ that you want to use. How will you generate the output that you want to rate? The procedure for this should be the same for all test conditions (differing only in the aspects that define the test condition).

Example:

_I will provide only an ATTG of `[ Genre: fantasy ]` in memory in an otherwise emptry prompt. For each output, I will do 3 generations with an output length of 600 characters for Krake and Euterpe using their respective default preset. I will later rate these outputs on output quality from 1 to 5._

### c) Decide On Your Significance Level And Staistical Power
Decide on your what? Okay, those are statistical concepts, sorry about those. If you would rather not think too hard on those, I recommend just going with significance level = .1 and power = .8 and move on to d).

If you are interested in more details click below
<details>
<summary>Details on significance level and power.</summary>
Okay so later you will be testing if any difference you found could represent something real or if is probably just due to chance. Significance describes your criteria for this testing

Significance level denotes the amount of proof you want to have for a difference before you assume it is something "real" and just not due to chance. In dubio pro... no difference. Unless we have _significant_ proof that there is a difference, we will assume that anything we found was just due to random variation of the AI. When do we have significant proof? Well, that is determined by the significance level (duh). The _lower_ the significance level, the _more proof_ we need for a difference until we assume it represents something beyond pure chance.

0.05 is a level commonly used in many fields of science. But for our purposes that might be a bit overkill in most cases.
0.1 is what I would recommend for applied low-stakes situations like NAI, where occasionally being wrong isn't super bad. You'll sometimes think you have found a difference when there actually isn't one, but it will only happen 1 out of 10 times.

Technically speaking, the significance level is how often you are fine doing a Type I error. Type I error means you are assuming that a result is due to a real effect when there actually isn't one. With a significance level of 0.1 you accept a chance of 10% of thinking you found a difference even though there really isn't one, and you are just looking at pure randomness.

Power determines your ability to find a difference, if there actually is one. It is the opposite of a Type II error. Type II error means erroneously assuming there is _no_ effect when there actually is one. A Power of 0.8 is commonly used in many scientific fields. It means you have a chance of 80% to find an effect if there actually is one.  
</details>

### d) Decide On Sample Size
You want to decide_beforehand_ how many outputs you want to collect and rate. To make an informed guess here you need to consider the size of difference you would like to be able to detect, your significance level, your power, and the number of test conditions you would like to compare. If you want a rough guideline and move on, use the following table:

Test conditions | Outputs _per condition_ (MINIMUM!)
-|-
2 | 14
3 | 20
4 | 24
5 | 27

_(This gives an sufficient sample size for detecting a medium effect with sig. level = .1, power = .8 and corrections for multiple testing)_

If you want more details on how to plan your sample size, click below.

<details>
<summary>Details on determining sample size</summary>