A few collected tips & tricks from either myself or that I have seen floating around the NAI discord.

In general, I will be focusing this wiki on text gen, so this guide will not be updated very frequently.

# Read The Docs!
Really, [this](https://docs.novelai.net/) should be the first thing you look at if you haven't already. There are some gems in there.

In addition, as with everything NAI, you want to read the [corresponding guide on the UKB](https://naidb.miraheze.org/wiki/Image_Generation).
 
# Use Tags!
Danbooru is part of the training data for NAI diffusion. Which means you can use its _extensive_ tagging system to steer your generation. Proper usage of the tag system can give you _amazing_ abilities to get the image just the way you want it!

I recommend browsing images on [Safebooru (SFW version of Danbooru)](https://safebooru.donmai.us/posts) to get a feel for how things are usually tagged. If you are interested in NSFW gens, browse [Danbooru (NSFW, obviously)](https://danbooru.donmai.us/posts).

The number of tags in the data can be a bit overwhelming, but [this overview](https://safebooru.donmai.us/wiki_pages/tag_groups) should help to give you an idea of how they are organized (link has no NSFW images, but still lists NSFW tags!). If you want to see image examples for NSFW tags as well, [here](https://danbooru.donmai.us/wiki_pages/tag_groups) is the Danbooru version.

Additionally, if you have an image similar to what you are trying to generate, there is a fantastic tool called [deepdanbooru](https://deepdanbooru.donmai.us). It will try to estimate the most likely tags for any given image. You can also run it locally by downloading it from [its repo](https://github.com/KichangKim/DeepDanbooru).

Not all tags will work. The more images there are for a tag, the better the chance the AI “gets it”. Sometimes strengthening a tag with a few `{}` can help.

Some obscure tags might work better on the full model, more common tags might work better on the curated one.

Many of the tags are somewhat counter-intuitive. Make sure to read the wiki entry for a tag if there is one!
        
## Some Especially Useful Tags
### Specify Number Of Characters
* Specify the number of characters with [_\<n\>boy(s)_](https://safebooru.donmai.us/wiki_pages/1boy.html), [_\<n\>girl(s)_](https://safebooru.donmai.us/wiki_pages/1girl.html) and [_\<n\>other(s)_](https://safebooru.donmai.us/wiki_pages/1other.html). So for example `2boys, 1girl` (but more than 1 char in a scene remains tricky).
* [`solo`](https://safebooru.donmai.us/wiki_pages/solo.html) combined with the tag `1boy`, `1girl` or `1other` if you want to make sure there is only one character in the image.
* [`solo focus`](https://safebooru.donmai.us/wiki_pages/solo_focus.html) for putting one character in focus and the rest in the background (maybe `character focus` as well?)

### Direct The Gaze
* [`looking at viewer`](https://safebooru.donmai.us/wiki_pages/looking_at_viewer.html) to direct the character's gaze towards the viewer. More useful tags to direct the gaze [here](https://safebooru.donmai.us/wiki_pages/tag_group%3Aeyes_tags) (scroll down to “gaze”).
    
### Specify General Composition
* Plenty of useful tags for directing image composition [here](https://safebooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)
* [`portrait`](https://safebooru.donmai.us/wiki_pages/portrait.html) to have an image focused on the face of a character

### Paint Her Black
* In an attempt to get more diverse gens, _Alexei P_ discovered that `African-American` will generate characters with a “light mocha [skin] tone”
* For darker skin, combine with `dark black skin`. Strengthen that term as needed (e.g., `African-American, {dark black skin}`)

### Background
Discord user _Myeong_Chung_ is working on a collection of prompts for specific background [here](https://docs.google.com/document/d/11sb3AOCE4B5CZeMELNL8PwWoIae2jkrdcz-UEJw_Ayc/edit?usp=drivesdk).

# Use The _Undesired Content_ Field!
The [_Undesired Content_ field](https://docs.novelai.net/image/undesiredcontent.html) is really useful to get rid of aspects of the image you do not want. Use it just like you would the prompt field, but in reverse – put in stuff you want _less_ off. The same rules as for the prompt apply here. So browsing potential tags can be useful here as well.

## Unwanted Content Presets
The presets already contain a selection of tags to subtract from your image.

Note that `nsfw` is part of those presets if you use the full model or the furry model! However, if you use `nsfw` as a tag in your prompt, it is automatically removed from the preset. This seems only true for `nsfw`. Other tags will remain in the preset. So if you use the _Low Quality_ preset and also prompt for `lowres`, it would be present both in your prompt _and_ in your UC.

### Anime Models
* _Low Quality_ contains: `nsfw, lowres, text, cropped, worst quality, low quality, normal quality, jpeg artifacts, signature, watermark, username, blurry`
* _Low Quality + Bad Anatomy_ contains: Same as _Low Quality_ + `bad anatomy, bad hands, error, missing fingers, extra digit, fewer digits`

_Note: `nsfw` is only part of the preset for the full model._
### Furry Model
* _Low Quality_ contains: `nsfw, {worst quality}, {bad quality}, text, signature, watermark`

# Prompt Emojis For Giggles!
As discovered by _Zaltys_, you can prompt emojis!
Example from _Zaltys_ from the NAI discord:

Prompt: `🌇🎆🎆🎆💑`

<img src="https://cdn.discordapp.com/attachments/1026353970739941396/1026828346681741322/s-1312392669.png" width="200"/>

_I have no idea why this should work!_ But apparently it does :shrug:.

Discord user _A Mystery_ is working on an overview for which emojis work well [here](https://docs.google.com/spreadsheets/d/1aTYr4723NSPZul6AVYOX56CVA0YP3qPos8rg4RwVIzA/edit#gid=0).

# SAVE (Yourself From Losing Your Gens)!
Make sure to save, save, save! Your prompts and images are **lost** when you close the tab.

I recommend installing a browser extension that caches your entries to text fields (I use [Typio Form Recovery](https://typiorecovery.github.io/)). That way, you at least should never lose a prompt.