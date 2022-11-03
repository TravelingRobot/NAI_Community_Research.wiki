* You want to find out which preset is the best for _you_?
* You would like to know whether the [attribute-format] is more effective for the lorebook than prose?
* You wish to test if you prefer Krake or Euterpe?

We humans have a unconscious tendency to judge things in a way that supports our prior beliefs (aka [confirmation bias](https://en.wikipedia.org/wiki/Confirmation_bias). This makes it tricky to compare anything related to text gen (methods, models, etc) without falling prey to [observer bias](https://en.wikipedia.org/wiki/Observer_bias).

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

### c) Decide On Your Significance Level And Power
Decide on your what? Okay those are statistical concepts, sorry about those. If you don't want to think to hard on those, I recommend just going with significance level = 0,1 and Power = 0,8.

If you are interested in more details click below
<details>
<summary>Details on significance level and power.</summary>
Okay so later you will be testing if any difference you found could represent something real or if is probably just due to chance. Significance describes your criteria for this testing

Significance level denotes the amount of proof you want to have for a difference before you assume it is something "real" and just not due to chance. In dubio pro... no difference. Unless we have _significant_ proof that there is a difference we will assume that anything we found was just due to random variation of the AI. When do we have significant proof? Well, that is determined by the significance level (duh). The _lower_ the significance level, the _more proof_ we need for a difference until we assume it represents something beyond pure chance.

0,05 is a level commonly used in many fields of science. But for our purposes that might be a bit overkill in most cases.
</details>

### d) Decide On Sample Size
You want to decide_beforehand_ how many outputs you want to collect and rate.