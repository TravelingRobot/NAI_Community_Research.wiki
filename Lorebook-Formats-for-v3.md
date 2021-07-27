# For new users (the tl;dr)<a name="the-tl-dr" />
For now, it looks like you will not be doing much wrong no matter the format you use. For beginners I would recommend you write your entries in [concise prose](#concise-prose), or [full prose](#full-prose) depending on what feels more natural to you.

## Can I just import my old AID world info in zaltys/catnip/featherlite, etc.?
In short: Yes, it just will not be the ideal for NAI.

Slightly longer answer (careful - mostly just _TravelingRobot's_ own opinion): In general most formats seem to work okayish, but will not be ideal for NAI. NAI's model are likely to have their own strength and weaknesses, and formats that played to dragon's strength might not play to Calliope's/Sigurd's strength. (Dragon: much bigger base model so better at "understanding" implied semantic relations, tight token/character limit so formats should use as little characters as possible; versus NAI models: need things to be spelled out more explicity, but no need to be super stingy with your characters)

# General notes on Lore Formats<a name="general-notes" />
A word of caution by _zaltys_:
> I'd recommend not going overboard with format research, as NAI is always working on new models and the way the 'formats' work is likely to change without much warning.

An analogy by _Gnurro _that I think is a good way to think about Lore entries (and context manipulation in general):
> the AI can be primed like people is kinda what this whole transformers thing is about.\
> It's like saying "green, lush, fresh" to make people more likely to say "plants".\
> All the shortened formats basically do that, but people think they do some hacking/computer thing, while it's actually a language thing. Transformers are just that good at simulating how people associate words.

## Which format is better?<a name="format-better" />
[First empirical results](https://github.com/TravellingRobot/NAI_Community_Research/wiki/Format-testing-results) found no significant difference between performance of different formats so far.

# List of Lore Formats<a name="list-formats" />
## Full Prose<a name="full-prose" />
So there is a bit of an ongoing debate of full prose versus condensed formats with OccultSage being the main proponent of using full prose for Lore entries. While I disagree with some of his points I'll try to present his arguments that I think are worth considering: 
* So far no conclusive evidence has been presented against either full prose or the more condensed formats
* *Well-written* full prose entries have the distinct advantage that they can be used to guide the style of the AI. (In that case you obviously drop the [] around your lore entries)
* In theory the style of condensed lore entries might leak into your output (but so far this has not been observed to be a huge problem for most common condensed formats enclosed in `[]` , even when testing in an empty prompt).
The following are things I _(TravelingRobot)_ *suspect* to be true (but take with a grain of salt):
    * Full prose give you plenty of syntactic sugar that *might* help making relationships between entities a bit more explicit. This could maybe help with defining more complex relationships/concepts
    * Condensed formats on the other hand let you focus on just the keywords you want to associate with a topic word. This *might* help with making the relationships between topic word + trait stronger (less "baggage" from connecting words as Rinter has put it)
So full prose or a condensed format? My take on it is that currently it seems like you will not be doing much wrong either way. So I would recommend to write the entries in what makes the most intuitive sense for you and feel free to experiment with other formats as you see fit.

## Simple Prose<a name="simple-prose" />
```
[ Mark is a 35 year old witty man. He is strong and has red hair. ]
```
[Simple prose](https://github.com/RinterWaptor/AID-research/wiki/Which-WI-format-is-for-me%3F) seems to work quite well in NAI (simple prose in this context = very short simple sentences). It is also well suited for beginners. A good starting point is to start with the topic word and try to not let the sentence run longer than 10 tokens. Then begin the next sentence either with the topic word of the entry or a signifier pronoun (he/she/it/his/her/its). This way the AI hopefully does not "forget" what you are talking about. Put `[  ]` around your entry. Put a space after the opening `[` and beore the closing `]` (so: `[ Mark words words. ]`).
If you want to experiment with more condensed formats: Transitioning to [NAI caveman](#caveman) is quite easy from concise prose.