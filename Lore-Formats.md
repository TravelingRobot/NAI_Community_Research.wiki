# For new users (the tl;dr)<a name="the-tl-dr" />
For now, it looks like you will not be doing much wrong no matter the format you use. For beginners I would recommend you write your entries in [concise prose](#concise-prose), or [full prose](#full-prose) depending on what feels more natural to you.

## Can I just import my old AID world info in zaltys/catnip/featherlite, etc.?
In short: Yes, it just will not be the ideal for NAI.

Slightly longer answer (careful - mostly just my own opinion): In general most formats seem to work okayish, but will not be ideal for NAI. NAI's model are likely to have their own strength and weaknesses, and formats that played to dragon's strength might not play to Calliope's/Sigurd's strength. (Dragon: much bigger base model so better at "understanding" implied semantic relations, tight token/character limit so formats should use as little characters as possible; versus NAI models: need things to be spelled out more explicity, but no need to be super stingy with your characters)

# General notes on Lore Formats
A word of caution by zaltys:
> I'd recommend not going overboard with format research, as NAI is always working on new models and the way the 'formats' work is likely to change without much warning.

An analogy by Gnurro that I think is a good way to think about Lore entries (and context manipulation in general):
> the AI can be primed like people is kinda what this whole transformers thing is about.\
> It's like saying "green, lush, fresh" to make people more likely to say "plants".\
> All the shortened formats basically do that, but people think they do some hacking/computer thing, while it's actually a language thing. Transformers are just that good at simulating how people associate words.

# Which format is better?
First empirical results by Basileus suggest no significant difference between single paragraph or multi-line prose, JSON, single or multi-line caveman (*n* for each format = 100, *ps* > 0.19 (not corrected for multiple testing!))

*(Note by TravellingRobot: I suspect that we may find once we are taking the **type** of entry into account that we might find differences. My theory is that the more abstract and the more relational you get the more you need the syntactic sugar of prose. For concrete things you might be better off just using something more condensed. Obv would need more testing)*

*(Methodology: default generation settings with maxed output length; scenario: Aliens-esque sci-fi action horror; moderately large context (~800 tokens with developed memory, A/N, preceding paragraphs, and a few other lorebook entries triggered as well, to make it as true to a "real world" use case as possible)*\
*(Exact results: Single paragraph prose: 78% consistency, JSON formatted: 78% consistency, Multi-line prose: 74% consistency, Single paragraph caveman:74% consistency, Multi-line caveman: 70% consistency)*

# Encapsulation signs
* Using ```[]``` seems to work best.
    * As always leave a space after the ```[```. (So: ```[ Mark...]```)
* Be mindful about using {}, you *might* get unwanted associations with programming languages (Valahraban)
    > the wiki people say {} is closer to the topic of programming/pure data and I'm inclined to agree