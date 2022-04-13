**The current study has finished data collection - big thanks to everyone who participated!**

A summary of the findings will appear here soon...

If you want to poke at the data yourself, you can access the data [here]()

***
**_Old explanation about study below (to be updated soon)_**

I am currently running a study, for which I need the help of the community. The gist of it is, I want to develop a high-quality rating scale, so we have a better tool to rate story quality. To do that, I require about 300 people to fill out a 15-minute survey. All you need to do is read a random AI-generated story and rate it on a bunch of questions. 

Data & findings will of course be made publically available with an open license (CC BY-SA 4.0).

You can find out more about my motivation for this below.

***

# Why do we need this anyway?

In the end, what we all truly care about when using NAI is getting coherent, well-written, creative stories. This is the reason we tinker with generator settings, Author's Note, Biases, etc... But without a good measure of story quality it is hard to judge when these things really affect the output the way you want to or if you are just kidding yourself. How does increasing Top K sampling by .05 impact coherence or creativity? Does it depend on the randomness setting? Or do all these sliders in reality do nothing at all and the devs are just playing an elaborate prank on us? If we had a good, well-constructed measure for this thing, we could run actual studies on these things and piece by piece put together how all these settings influence the story on a grand scale.

# "But AI researchers already use human ratings for these things"

The tl;dr is AI researcher are extremely intelligent people, and their papers make my head hurt for me being dumber than they are. However, they are not psychometricians, and so their way of rating story quality sucks big time. These measures will not help us get better smut stories. Getting usable data from human raters require you to understand how they approach stories, and building your scale based on real data.

Here is the thing - measuring a complex concept like "story fluency" or "coherence" with a single question is terrible. If you are _really_ interested in why, [this article](https://link.springer.com/article/10.1007/s11747-011-0300-3), for example.

But in a nutshell: The measures commonly used by AI researchers for rating stories by humans are not great. Even if you happen to ask well-written questions (some are not, though), results will still be unreliable and have low predictability. That is just the fate of using scales with only one item. Single-Item measures are also terrible for many types of statistical analyses (even just reporting things like the mean is very questionable). The fact that none of the commonly used items did go through any preliminary testing to see if they work well, probably makes the whole issue even worse. Furthermore, just because your theory says that the deciding aspects of AI generated stories are fluency, relevancy, coherence and whatever, does not mean that the average human actually thinks or perceives these categories when rating stories. The constructs used by human to assess stories might have a very different structure than your theory. Which is why you need to check your scale before you wreck your scale. Otherwise, you think you are measuring one thing, but you are really just measuring a bunch of nonsense. I regularly consult people on scale construction in my job, and I have never seen a purely theoretical scale survive real-world data. Humans are complicated...go figure.

# So what will you do with this data?

Once we hit 300 responses, I will close the survey and post the data on GitHub and post the link in here (data will be under a CC BY-SA 4.0 license). So everyone that wants to have a go at poking at the data can do so. Once I get around to it, I will try to analyze which items belong together and if I can make sense of that structure (doing an exploratory factor analysis). Expect that to take a bit of time. Based on that, I will propose a scale based on psychometric best practices for rating properties of stories. The results and the scale will also be posted on GitHub (again under CC BY-SA 4.0 license). I might at some other point try to confirm that scale with extra data for some fine-tuning (running a confirmatory factor analysis), but the scale should already be fine to use at that point. So if anyone wants to go ahead and do an actual study on the effect of Top-A-Sampling/Randomness-Settings/Token-Biases/Filling-the-lorebook-with-goose-memes on story quality will have a high-quality instrument to do so.