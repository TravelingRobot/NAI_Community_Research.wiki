First of all, also take a look at [this page on the NAI knowledge base](https://naidb.miraheze.org/wiki/Directing_AI_Generation) about A/N categories.
* Note on the list of attributes (TravellingRobot): Just because some attributes (like attributes for Authors, Genres, etc.) have good looking associations when using discovery methods, that does not necessarily mean that they do influence the *output* in the expected way. From some outputs I have seen it seems like Siggy gets genres, authors, tags or similar from Amazon reviews etc. So attributes discovered this way might not automatically translate into having an impact on Sigurd's writing style. Therefore I urge all researchers to not only explore if the AI has good looking associations for a specific attribute, but to **also test if this attribute actually influences output in the desired way**. If we ever want to produce useful lists of attributes for A/N instructions we **must** make sure these attributes actually *do* something meaningful with the output.
* Unless otherwise noted, all listed attributes have only seen very limited testing (mostly empty prompt or almost empty prompt). So behaviour in actual play is unknown. I'd be happy to hear back about play reports for these in the community research channel!
# The Big 3: Author / Tags / Genre
The following categories are the ones *actually used in the fine-tune* (Zaltys) 
```
[ Author: <author>; Tags: <tag list>; Genre: <genre list> ]
```
It is currently recommended to write your own A/N in this format as well.
## List of attributes for ```Author```:
In general, be wary of using only `[ Author: ]` on its own in A/N without any other traits. For some (but not all) authors, the AI will talk about the author and its work instead of actually *writing a story in the style of the author* (seems especially true for well-known authors?). I suspect that author might good as *reinforcement* for other A/N traits, but be careful about using it on its own. (TravellingRobot)

* `Charlaine Harris` for mystery stories (Basileus, TravelingRobot)
* `Terry Pratchett` whimsical, punchy style. Confirmed to work well in  actual play (Cass, Kalmarr)
### Romance
* `J.R. Ward` (Basileus, TravelingRobot)
* `Sylvia Day` (Basileus, OccultSage)
* `Nalini Singh` (Basileus, TravelingRobot)
* `Kresley Cole` (Basileus, TravelingRobot)
### Children Book Authors
* `Dr. Seuss` (Cass)
* `A. A. Milne` (Cass)
### Crime / Murder Mystery
* `Agatha Christie` seems great for murder mysteries (Cass, TravellingRobot)
* `Arthur Conan Doyle` quite strong in initial testing. Siggy knows the recurring support characters (like Lestrade) and clearly tries to imitate the writing style (TravelingRobot)
### Horror Authors
* `Stephen King` (Basileus,  TravelingRobot)
* `Clark Ashton Smith` gives strong Weird Tales vibes (placebomancer)
* `H. P. Lovecraft` Weird Tales vibes obviously, also seems to imitate the writing style quite well (various)
### Fantasy Authors
* `J.R.R. Tolkien` introduced LOTR characters in initial testing, would be good to hear from actual playtests how good it works (Basileus, TravelingRobot)
* `Robert Jordan` (Kalmarr)
* `Brandon Sanderson` (Cass)
* `J. K. Rowling` During initial testing this has Potter characters show up reliably. Would be good to hear experiences from actual play. (Cass, TravellingRobot) 
   * Confirmed that in actual play, with unrelated tags, Harry Potter characters or story aspects have not been introduced. As Author, uses interesting descriptive style of prose in outputs. (Kalmarr)
* `George R. R. Martin` (Kalmarr)
* `Tad Williams` (Basileus, TravelingRobot)
* `Mark Lawrence` (Basileus, TravelingRobot)
* `Peter V. Brett`(Basileus, TravelingRobot)
* `Joe Abercrombie` (Basileus, TravelingRobot)
* `Robert Jordan` (Basileus, TravelingRobot)
* `Terry Goodkind` (Basileus, TravelingRobot)
* `Patrick Rothfuss` (Basileus, TravelingRobot)
### SciFi Authors
* `Arthur C. Clarke` (Basileus, TravelingRobot)
* `Neal Stephenson` for Cyberpunk (Cass)

## List of attributes for ```Tags```:
Think of these as the theme(s) of the story (?). Initial testing suggests that `Tags` is very flexible and can work with a wide array of keywords.
* `military`  (zaltys, TravelingRobot)
* `war` sort of works, but seems a bit weak in initial tests (Basileus, TravelingRobot)
* `female protagonist` - needs more testing, sort of works but might need additional attributes to be good (zaltys, TravelingRobot)
* `France`: Seems to always give you something in Paris? (zaltys, TravelingRobot)
    * most other countries seem *not* to work or only unreliably so (tried: Japan, Germany, USA, UK, China). `setting` might be better in general for those (see below)
* `adventurous` or `adventure`: some more thorough testing to compare them would be nice - they *are* different tokens so they might have different effects, just difficult to determine what it is. (placebomancer, TravelingRobot)
* `conspiracy` (Cass, TravelingRobot)
* `private eye` works, but initial testing suggests it likes to go off into scifi or fantasy territory. Think cases with vampires, abductions by aliens, etc. Might need other attributes to stay on the sane side. (Cass, TravelingRobot)
* `religion` can give you stories about priests or attempts at religious texts
* `love story` note that this just on its own seemed to have worked better than `Genre: romance` in initial testing (Cass, TravelingRobot)
### Fantasy / Magic / Supernatural
* `Fantasy` better capitalized, needs comparison to usage in Genre (various)
* `magic` seems good for stories with magic schools and wizards (TravelingRobot)
* `occultism` needs more testing but seems to work work for any magic/paranormal related theme from "magic schools" over witches to excorcism (Cass, TravelingRobot)
* `witchcraft` similar to occultism, but more focused around witches. Shocking, I know. Initial testing also suggest associations with the Harry Potter universe - cameo characters might turn up. If you want to avoid that try `witches` (Cass, TravelingRobot)
* `supernatural` seems like a weak tag in initial testing; associated with vampires, ghosts (Cass, TravelingRobot)
### SciFi
* `time travel` (Cass, TravelingRobot)
* `cyberpunk` might have slightly different effects in Tags versus Genre, needs to be tested. Can be combined with 'Genre: Western' to give you post-apocalyptic scenarios (might pull from Fallout New Vegas) (Cass)
### Character types
* `robots` (zaltys, TravelingRobot)
* `wizards` (Cass, TravelingRobot)
* `Elves` initial testing suggests it works better capitalized (Cass, TravelingRobot)
* `wizards` (Kalmarr, Cass, TravelingRobot)
* `witches` (Kalmarr, Cass, TravelingRobot)
* `covert agents` (Cass,  TravelingRobot)
### environments
Initial tests indicate that you can use `Tags` to indicate the environment the story/scene takes place.\
Examples that have been tried and seem to work: `forest`, `ocean` (Basileus, TravelingRobot)
### Topic Matters
In general, throwing in topic matters into `Tags` seems to work quite well. Sigurd will either talk about the topic or introduce characters or places that fit with it. A lot of those might be most useful for temporary injection for certain characters of certain situations - might also be useful for generators.
* `architectural` will focus on architectural details. Good for temporary injection to describe a building? (Cass, TravelingRobot)
* `paleontology` tends to work in description of dinosaurs. Not sure about the usability - maybe for Jurassic Park adventures? (Cass, TravelingRobot)
* `mixology` will make Sigurd more likely to introduce bartender characters in initial testing (Cass, TravelingRobot)
### Objects
It looks like you can throw almost any object into `Tags` and Sigurd might try to somehow incorporate these into the story. Just giving `bread` for example might lead to bakeries and bakers in the story.\
Exanples that have been tried and seem to work: `bread`, `candle` (Cass, TravelingRobot)
### Specific fictional universes
* `Conan the Barbarian` (placebomancer, TravelingRobot)
* `Discworld` (Kalmarr, Cass, TravelingRobot)
* `Hogwarts School` might go well together with `witchcraft`? (Cass, TravelingRobot)

## List of attributes for ```Genre```:
* `adventure` might be worth to explore differences of 'adventure' as **tag** versus **genre** (Cass, TravelingRobot)
* `Horror` (Fuzzy)
* `memoir` (Cass, TravelingRobot)
* `noir` (various)
* `mythological` (djhato)
* `religion` similar to having it in `Tags`? Can give you stories about priests, churches etc. or attempts at religious texts (djhato)
* `Western` quite strong keyword in initial testing. Seems to work slightly better capitalized? (Cass, TravelingRobot)
### Fantasy
* `Fantasy` seems to work better capitalized (various)
* `dark urban fantasy` worked slightly better lowercase in initial testing. (various)
* `High Fantasy` stronger in initial testing than just `Fantasy` (Vegetables are not geese, TravelingRobot)
### SciFI
* `cyberpunk` can be combined with 'Genre: Western' to give you post-apocalyptic scenarios (might pull from Fallout New Vegas) (Cass, TravelingRobot)
* `dystopian` (Cass, TravelingRobot)
* `sci-fi`, `SciFi` and `science fiction` all kind of work, but seem surprisingly weak in initial testing - maybe too broad? (TravelingRobot)
* `time travel` still needs to be compared to putting this in Tags (TravelingRobot)
* `Space Western` seems to work better capitalized. Initial testing suggests Sigurd knows the Genre but the attribute on its own seems a bit weak. Might need a fitting context to be good (Cass, TravelingRobot)
### Non-Fiction
* `cooking` (Cass)
* `Art` gives you discussions of art forms. Initial testing indicates it might be better capitalized? (Cass)
* `how-to` for writing instruction manuals and guides (Cass, TravelingRobot)

# Little Helpers: Emergent Categories
The following categories were *not* in the meta-data of the fine-tune. Nonetheless, they have been tested and seem to be useful for steering the writing of Sigurd. Thus, these categories can be seen as emergent properties of the model. In general these are weaker than the Big 3 described above (`Author`, `Tag`, `Genre`). In contrast to the Big 3, these should not be capitalized. If you are not using any of the Big 3 categories, it is recommended to still prepend an empty `[ Genre:]`.\
Example:
```
[ Genre:]
[ period: Edo]
```
## `style`
* `poetic` (OccultSage)
* `mythological` seems to combine nicely with `Genre: mythological` if you want a text written like ancient mythology (djhato)
* `mysterious` on its own this mostly seems to pull standard fantasy/magic themes, but in combination with other attributes this can lead to a more brooding tone. Combining this with `Genre: religious` can give you descriptions of ominous religious rituals for example. (djhato, TravelingRobot)
* `detailed` what it says on the tin. Sigurd will come up with additional details about characters in the story (not sure if for things as well?) (various)
* `clinical` (Potato)
* `dark` also works in `tone`, unclear which achieves better results. Tends towards demon story in initial testing, but this might be heavily influenced by the type of context (various)
* `play, stage directions` Can give you output in the format of a play. Probably best to use these two in combination. In initial testing `play` alone was too weak and `stage directions` produces text with *only stage directions and nothing else*. (oliacym, TravelingRobot)
* `playwriting` seems more focussed on writing *about* plays? Although this probably could work for plays it looks to be weaker than the attributes above (Cass, TravelingRobot) 

## `tone`
* `gritty` seems good for harsh low-life stories (various)
* `dark` also works in `style`, unclear which achieves better results. Tends towards demon story in initial testing, but this might be heavily influenced by the type of context (various)

## `period`
* `Edo` (OccultSage)
* `modern times` (Fuzzy)
* `Middle Ages` or `Medieval` (Vegetables are not Geese, TravelingRobot)

## `setting`
* `The Big Sleep (1939-40)` seems to give you Noir crime. Other movie titles might also work? (Cass)
* `Toy Story` (Cass)
* `Mass Effect` works quite well. Pulls knowledge about Shepard, Reapers, etc. (Covalent, Cass)
* various countries like `France`, `Japan` etc. Initial testing suggests `setting` might work slightly better than using the trait `location` for this, but needs more testing. (TravelingRobot)
* `Stargate` (Shincore)

## `site` or `source`
Both `site:` and `source:` seem to work similarly well, more testing is needded here.
* `https://powerlisting.fandom.com/wiki/Superpower_Wiki` seems to pull info from this wiki. If you enter a name into an empty prompt it will assign these characters various super-powers. Might be useful for generators? Other fandom wikis might be worth trying as well. (Shincore)
* `https://www.4chan.org/` start your prompt with something like `Anonymous 06/27/11(Mon)01:24:16 No.15396072` and you got yourself a 4chan generator. The grammar might still be too good though... (Shincore, TravelingRobot)

## `pairing`
Can be used to introduce well-known characters into the story. However, the characters are not necessarily introduced in the story together.\
The format seems to use `/` so for example `pairings: Santa/Devil` will introduce both Santa as well as Satan into the story.\
In principle any character should work, but Sigurd might only know about some famous characters and not about others. For example, Sigurd does not seem to know much  about `Starsky/Hutch` without extra Lorebook entries (it usually makes Starsky female), but it knows enough about Marvel characters that `Ironman/Hulk` works out of the box. Reinforcing with Lorebook entries might be a good idea in some cases, though. Also, some weirder parings might confuse Sigurd enough for him to on only introduce one character. (Cass, Shincore, TravelingRobot)\
The following is a list of pairingsthat seem to work well:
* `Santa/Devil` (Cass)
* `Ironman/Hulk` (Shincore)

## `pace`
* `slow` has been reported to slow down the tonal pacing of the story (Cass)