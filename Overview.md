# Table of Contents
[Introduction](#Introduction)\
[The tl;dr (for new users)](#the-tl-dr)\
[Lore formats](#lore-formats)\
[Author's Note](#authors-note)\
[Instructions to the AI](#instructions-ai)\
[Generation Settings](#generation-settings)

# Introduction
In here I try my best to pull together the key findings from people's research efforts in #community-research in the NAI discord. People are moving very fast and are discovering cool new things every day. However, I think at this point we need to start to pull everything together and the later we start the more work might be wasted.

I am basically working backwards through the chat log, skimming the messages and trying to summarize what I think are key findings. Expect a ton of spelling mistakes and lots of stuff missing (there just is too much, I have to really skim through the chat logs). I cannot stress enough this is very very preliminary - use at your own risk!

Mainly my hope is that this will assist people in their research efforts a bit and to provide something for people that like to use some experimental ideas until they are more definitely confirmed by testing (and then hopefully end up on the [NAI wiki](https://naidb.miraheze.org/wiki/Main_Page))

**To be clear: This is not meant to be a replacement for the [NAI Wiki](https://naidb.miraheze.org/wiki/Main_Page) (nor could it be)! This is a supposed to be a log of the frenzy of early research activity on the NAI discord after NAI entered open beta. If you are looking for advice on using the AI with methods that are *known and confirmed* to work use the NAI wiki!**

# The tl;dr (for new users)<a name="the-tl-dr" />
For now, write your entries in [concise prose](https://github.com/RinterWaptor/AID-research/wiki/Which-WI-format-is-for-me%3F). Put [] around them. For entries longer than a few words, repeat the title word  of the entry or signal pronoun (he/she/it) every 10 tokens to make sure the AI does not "forget" what you are talking about.
* Example: ```[ Mark's a 35 year old witty man. He is strong and has red hair.]```

## Can I just import my old AID world info in zaltys/catnip/featherlite, etc.?
In short: Yes, it just will not be the ideal for NAI.

Slightly longer answer (careful - mostly just my own opinion): In general most formats seem to work okayish, but will not be ideal for NAI. NAI's model are likely to have their own strength and weaknesses, and formats that played to dragon's strength might not play to Calliope's/Sigurd's strength. (Dragon: much bigger base model so better at "understanding" implied semantic relations, tight token/character limit so formats should use as little characters as possible; versus NAI models: need things to be spelled out more explicity, but no need to be super stingy with your characters)

# Lore formats<a name="lore-formats" />
## Which format is better?
First empirical results by Basileus suggest no significant difference between single paragraph or multi-line prose, JSON, single or multi-line caveman (*n* for each format = 100, *ps* > 0.19 (not corrected for multiple testing!))

*(Note by TravellingRobot: I suspect that we may find once we are taking the **type** of entry into account that we might find differences. My theory is that the more abstract and the more relational you get the more you need the syntactic sugar of prose. For concrete things you might be better off just using something more condensed. Obv would need more testing)*

*(Methodology: default generation settings with maxed output length; scenario: Aliens-esque sci-fi action horror; moderately large context (~800 tokens with developed memory, A/N, preceding paragraphs, and a few other lorebook entries triggered as well, to make it as true to a "real world" use case as possible)*\
*(Exact results: Single paragraph prose: 78% consistency, JSON formatted: 78% consistency, Multi-line prose: 74% consistency, Single paragraph caveman:74% consistency, Multi-line caveman: 70% consistency)*

## Encapsulation signs
Using [] seems to work best.

## Rando's JSON/Python Dict style
* Essentially make a JSON and then minify it to one whole line
### Why use JSON?
* Can be manipulated with code
* Useful for using scraped content as Lore entry
### Examples:
```[{"Aliens":{"speciesType":"dangerous and terrifying insectoid monsters","behaviors":"ambush predators who strike with stealth and speed","motives":"behavior is driven by instinct, hunger, and animalistic cunning","appear":"Aliens are tall and sleek with serpentine grace and sinuous tails. Alien bodies are covered in glistening dark black chitin with sharp claws and teeth."}}]```

```[{"Lucy":{"sex": "female","speech": "Lucy is a mute & speaks only in sign language.","hair": "shining golden, very long", "skin": "pale white, heavily scarred", "eyes": "bright blue, sparkle brilliantly", "wears": "polished black leather armor", "weighs": "fifty five pounds", "height": "3.5", "race":"angel (wingless)"} }]```

```[{"Albedo":{"nameFull":"Albedo","gender":"female","age":"18","race":"succubus","height":"170cm","weight":"90lbs","eyes":"golden/silted-pupil","hair":"black","skin":"white","appear":"black feathered wings, large breasts","wears":"a white dress with golden spiders web, black angel wings, and a golden necklace, white horns on head","mind":"calm, level-headed, strict, capable, loves Ainz/Momonga, hates humans","summary":"Overseer of the Guardians of the Great Tomb of Nazarick, virgin, created by Tabula.","class":"Unholy Knight","powers":"Succubus, Immune to disease, high offensive power, high defense power"}}]```

## Rando's revised "no more JSON format" (sorry for the name. If it sticks we can call it something else?)
> JSON is making me mad. When an unlikely result (like an elf child being 70 in Overlord) happens, it still tends to go nuts and grab info even outside the brackets and inside other brackets.I'm testing out converting it to a format that reminds the AI who it's talking about for every category.

```[Mare nameFull: Mare Bello Fiore; Mare gender: male; Mare age: 76; Mare race: Dark Elf; Mare height: 104cm; Mare weight: 42lbs; Mare eyes: right eye blue, left eye green; Mare hair: brown; Mare skin: tan; Mare appear: young dark elf child, looks feminine (is male), crossdresser; Mare wears: blue dragon scale suit, white vest with gold embroidery, short white skirt, green leaf cloak, white gloves, a black wooden staff, an acorn necklace; Mare mind: shy, cowardly, reads books, lazy, dislikes talking, likes sleeping, likes to eat, innocent; Mare summary: Floor Guardian of the 6th floor with his twin sister Aura, created by Bukubukuchagama.; Mare class: Druid; Mare powers: high leveled magical power, speed, endurance, enhanced strength, invisibility;]```

## Monky's NAI Caveman
* Use <= 18 tokens per line
* Repeat signal pronoun (he/she/it) every 10 token (so about middle of the line)
* Might work better with "Descriptions: Write in prose" in A/N. (RollForPanda)
### Examples
```[ Lucy hair shining golden, very long, her skin pale white, heavily scarred]\
[ Lucy eyes bright blue, sparkle brilliantly, her outfit polished black leather armor]\
[ Lucy weighs fifty five pounds, she three and half foot tall]
[ Lucy note: wingless angel]
```

```[ Lydia AI 'Miss Fortune' shuttle, Lydia and 'Miss Fortune' belong Zennifer]\
[ Lydia operates 'Miss Fortune' shuttle, her objective deliver packages for Zennifer]\
[ Lydia speech program features drunken accent, her behavior analytical helpful by design]\
[ Lydia projects herself throughout shuttle interior, her avatar luminescent pink hologram]\
[ Lydia is unfamiliar with you]
```
## Regex magic for lore keys<a name="regex" />
* Important to note: *Regular* keys are case-insensitive, but *regex keys* are not. Flags are now supported so you can just add the *i* flag to make regex keys case-insensitve ```/giraffe/i```
* Using placeholder with regex (Yaflow): you need the $ before regex too so: ```$/${name}/```
* Regex AND pattern (Valahraban): Matches a paragraph with the 3 (or less, or more) words in any order. ```/^(?=.*word1)(?=.*word2)(?=.*word3).*$/```
* ~~Regex NOT pattern 1 (Valahraban): Does *not* match a word if certain words are in front of it. ```/(?<!(Gold|Pink) )Rathian/``` matches "Rathian" only if it is not preceded by "Gold" or "Pink" (so "Gold Rathian" is not a match)~~ (does work on some browser, but not on all. So this one might break for some people. Usage not recommended, especially if you want to share your lore entries *thanks for the heads-up Bunny!*)
* Regex NOT pattern 2 (Valahraban): Does *not* match a word if certain words are after it. ```/Deviant(?! (Rathalos|Rathian|Monster))/``` matches "Deviant" if not followed by "Rathalos", "Rathian" or "Monster" (so "Deviant Monster" is no match)

## Where should I position entries?
### OPVAM's scaffolding system
* uses newline insertion

Position|Priority|Reserve|Type
-|-|-|-
-12|-100|200|Memory
-10|-200|100|Lore: Concepts (multiple)
-10|-300|100|Lore: Places (multiple)
-10|-400|100|Lore: Races (multiple)
-10|-500|100|Lore: Factions (multiple)
-8|-600|200|Lore: Editors's Note
-6|-700|100|Lore: Characters
-4|-800|200|Author's Note
0|0|512|Story

#### What is "Editor's Note"?
OPVAM had the idea to split up the Author's note into two entries:
* Editor's Note: The overall theme/structure to your story
* Author's Note: Things you want to change as the story progresses
##### Example:
Original Author's Note:\
```[ Author's note: This is a story about the Game of Thrones. Writing Style: detailed, gritty. Setting: medieval. Theme: violence, gore. Rating: M.]```

New Editor's Note (at insertion -8):\
```[ Author's note: This is a story about the Game of Thrones. Writing Style: detailed, gritty. Setting: medieval. Theme: gore.]```

New Author's Note (at insertion -4, closer to front of context and thus more likely to be used by the AI):\
```[ Author's note: In this scene Jon battles a White Walker]
[ Rating: M]
[ Theme: action]
```

*(Zaltys cautioned against the use of ```[ Editor's Note: ...]``` - the training set has no mention of "Editor's note", but many mentions of "Author's note" so using ```[ Author's Note: ...]``` for both A/N and the "Editor's note" should prove stronger. Think of it as one Author's note distributed over context. Still needs to be confirmed by testing though.)*

### Should I split up entries over different positions (like in EWIJSON Featherlite/Futureman)?
Not much research on it yet I believe...

## Various Lore tricks
* Make someone mute (Monky):
```[ speech: Lucy is a mute & speaks only in sign language]```
* Making invisibility work (Valahraban):
```[ Invisibility cloak makes user imperceptible, completely transparent& hidden from sight.]```
* Breaking tropes (Monky) for characters that defy normal tropes: Try doing ```note:``` right before the tricky bit
* Mixed ethnicity (Shincore): ```Asian&'Pacific Islander' mix``` (this is without using the word ethnicity)

### Symbols & Punctuation
* Binding words together (Shincore): Use '...'. ```Asian/'Pacific Islander'``` for an Asian Pacific Islander, ```'fully automated'```, ```'first name last name'```, etc.
    * Note by Rinter: >"[in AID] ' and _ had some overlapping use case, but generally ' was literal and _ was instructional. Literal in the sense that you're telling the AI to always write it this way, exactly."
* & still seems to work as 'and' for lists (basically a replacement of ","; as in CAT<nip>, etc.) (Noli, Shincore)

# Author's Note<a name="authors-note" />
* Not too much research into good keywords to use, I believe (apart from  what [we already had for AID](https://justpaste.it/9ofj1))?
## A/N categories (Shincore, GruntBull)
```setting:
writing style: (suggested by Shincore: "strikingly vivd& descriptive& verbose")
format: (suggested by Shincore: "rewrite input text in prose and the story continues")
theme: 
author:
focus:
genre:
rating:
scene:
goal:
situation:
storyline:
Tone: (not too strong)
```
## Example
(from Shincore)\
```[use first person perspective;setting: modern day USA;writing style: strikingly vivid, descriptive, inventive, talkative;format: rewrite input text in detailed and verbose purple prose;genre: LITEROTICA;rating: XXX-rated;content warning: ...;storyline: ...]```

# Director Instructions to the AI<a name="instructions-ai" />
* You can use [] in your input to give "instructions" to the AI\
```[describe:a gun fight;]```

## List of confirmed commands for director notes (Monky & GruntBull)
* [ Input: ...]
* [ Action: ...]
* [ Setting: ...]
* [ Event: ...] (very strong, *but* it seems the AI doesn't describe it, the AI assumes it happened. For example if you want an Event where a person is hit by a lightning bolt, the story is likely to continue after it is assumed to have been described and happened. This obviously limits the usefulness of this command.)
* [ Describe: ...]
* [ POV: ...]
* [ Do: ...] (also see below, assumes protagonist) 
* [ Say: ...] (weaker than the rest, but works. Also see below, assumes protagonist) 

## Director's note for a COYA style (Rando)
You can also use this to mimic AID's COYA style with [say/do: Your text] - no awful AID fine-tune necessary! (e.g.: ```[ say: "Hello how are you doing"]```, ```[ do: Smash in the door]```)
Initially this was used in combination with the following in memory:
```
[ Rewrite Input text in prose and the story continues.]
[ Rewrite Say text in dialogue and the story continues.]
```
But it seems like even these instructions are not strictly necessary? (Needs confirmation)

# Generation settings<a name="generation-settings" />
Also check #generation-settings in the NAI discord, I currently have no time to also summarize stuff in there. (Note that NAI let's you easily import/export generation settings. I only write them down here so we can begin to see patterns)

## Monky's preferred settings 
>(currently slightly prone to being repetitive after a few paragraphs of AI output)

Variable|Setting
-|-
Randomness|0.8
Max Output Length|60
Min Output Length|20
Top-K Sampling|disabled
Nucleus|disabled
Tail-Free Sampling|0.5
Repition Penalty|1.2
Repition Penalty Range|512
Repitition Penalty Slope|4.05

## Shincore's settings 
> (alteration of Monkys)

Variable|Setting
-|-
Randomness|0.8
Max Output Length|60
Min Output Length|30
Top-K Sampling|disabled
Nucleus|disabled
Tail-Free Sampling|0.8
Repition Penalty|1.3
Repition Penalty Range|512
Repitition Penalty Slope|2.97

## Vegetables are not geese settings

Variable|Setting
-|-
Randomness|0.65
Max Output Length|60
Min Output Length|20
Top-K Sampling|disabled
Nucleus|disabled
Tail-Free Sampling|0.5
Repition Penalty|1.4
Repition Penalty Range|512
Repitition Penalty Slope|3.33