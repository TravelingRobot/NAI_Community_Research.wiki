First of all, also take a look at [this page](https://naidb.miraheze.org/wiki/Directing_AI_Generation) about A/N categories.
* Note on the list of attributes (TravellingRobot): Just because some attributes (like attributes for Authors, Genres, etc.) have good looking associations when using [discovery methods](link to research page here), does not necessarily mean that they do influence the *output* in the expected way. From some outputs I have seen it seems like Siggy gets genres, authors, tags or similar from Amazon reviews etc. So attributes discovered this way might not automatically translate into having an impact on Sigurd's writing style. Therefore I urge all researchers to not only explore if the AI has good looking associations for a specific attribute, but to **also test if this attribute actually influences output in the desired way**. If we ever want to produce useful lists of attributes for A/N instructions we **must** make sure these attributes actually *do* something.
# The Big 3: Author / Tags / Genre
The following categories are the ones *actually used in the fine-tune* (Zaltys) 
```
[ Author: <author>; Tags: <tag list>; Genre: <genre list> ]
```
## List of attributes for ```Author```:
In general, be wary of using only `[ Author: ]` on its own in A/N without any other traits. For some (but not all) authors, the AI will talk about the author and its work instead of actually *writing a story in the style of the author* (seems especially true for well-known authors?). I suspect that author might good as *reinforcement* for other A/N traits, but be careful about using it on its own. (TravellingRobot)

* `Terry Pratchett` whimsical, punchy style (Cass, Kalmarr)
* `Agatha Christie` seems great for murder mysteries (Cass, TravellingRobot)
### Children Book Authors
* `Dr. Seuss` (Cass)
* `A. A. Milne` (Cass)
### Fantasy Authors
* `Robert Jordan` (Kalmarr)
* `Brandon Sanderson` (Cass)
* `J. K. Rowling` During initial testing this has Potter characters show up reliably. Would be good to hear experiences from actual play. (Cass, TravellingRobot)

## List of attributes for ```Tags```:
Think of these as the theme(s) of the story (?)
* `military`  (zaltys, TravelingRobot)
* `robots` (zaltys, TravelingRobot)
* `female protagonist` - needs more testing, sort of works but might need additional attributes to be good (zaltys, TravelingRobot)
* `France`: Seems to always give you something in Paris? (zaltys, TravelingRobot)
    * most other countries seem *not* to work or only unreliably so (tried: Japan, Germany, USA, UK, China)
* `adventurous` or `adventure`: some more thorough testing to compare them would be nice - they *are* different tokens so they might have different effects, just difficult to determine what it is. (placebomancer, TravelingRobot)
* `Conan the Barbarian` works well but is quite literal - expect Conan to show up. (placebomancer, TravelingRobot)

## List of attributes for ```Genre```:
* `Fantasy` seems to work better capitalized (various)
* `adventure` might be worth to explore differences of 'adventure' as **tag** versus **genre** (Cass, TravelingRobot)
* `Horror` (Fuzzy)
* `memoir` (Cass, TravelingRobot)
### SciFI
* `cyberpunk` (TravelingRobot)
* `dystopian` (Cass, TravelingRobot)
* `sci-fi`, `SciFi` and 'science fiction' all kind of work, but seem surprisingly weak in initial testing - maybe too broad? (TravelingRobot)
### Non-Fiction
* `cooking` (Cass)
* `Art` gives you discussions of art forms. Initial testing indicates it might be better capitalized? (Cass)
Tone (instead of writing style, placebomancer)

* ``hAuthor
https://discord.com/channels/836774308772446268/837581164436258837/859928409195020298
https://discord.com/channels/836774308772446268/837581164436258837/859928825759793173
https://discord.com/channels/836774308772446268/837581164436258837/859930487732699146
https://discord.com/channels/836774308772446268/837581164436258837/859930994428739584

Word choice
https://discord.com/channels/836774308772446268/837581164436258837/859896188500049960
https://discord.com/channels/836774308772446268/837581164436258837/859921910069723147
https://discord.com/channels/836774308772446268/837581164436258837/859927553594097695

Period
https://discord.com/channels/836774308772446268/837581164436258837/859932781115473920

Setting
https://discord.com/channels/836774308772446268/837581164436258837/859934068535722045

Pace?
https://discord.com/channels/836774308772446268/837581164436258837/859950544089251850

Note done placebomancer's method:
https://discord.com/channels/836774308772446268/837581164436258837/859870278909034506
https://discord.com/channels/836774308772446268/837581164436258837/859871981993590785
https://discord.com/channels/836774308772446268/837581164436258837/859875267080880168
https://discord.com/channels/836774308772446268/837581164436258837/859897445425217537

Continue here
https://discord.com/channels/836774308772446268/837581164436258837/859956162024046612