# Symbols & Typography
(also see [corresponding section on the NAI wiki](https://naidb.miraheze.org/wiki/Experts%27_AI_Tips#Typography_Symbols))
* ```''``` for binding words together (Shincore): Use '...'. ```Asian/'Pacific Islander'``` for an Asian Pacific Islander, ```'fully automated'```, ```'first name last name'```, etc.
    * Note by Rinter: >"[in AID] ' and _ had some overlapping use case, but generally ' was literal and _ was instructional. Literal in the sense that you're telling the AI to always write it this way, exactly."
* ```&``` still seems to work as 'and' for lists (basically a replacement of ","; as in CAT<nip>, etc.) (Noli, Shincore)
    * ```&``` appears to be a powerful list separator. The AI seems to use the list items more reliably in concise formats. Uncertain of value in full prose. (Kalmarr)
* ```()``` for giving specifics (RollForPanda): "I'm finding a lot of use for ( ) when describing something specific" (also see RollForPanda's Asari and Turian examples above for usage)
* ```***```, ```~~~```, and maybe even ```◇ ◇ ◇``` (Various): can be used to mark a time/scene jump (can also use new lines, but these seem to be weaker).
    * (Note: ```***``` should work best for v3 (Finetune, Zaltys))
* `;` might be a good seperator for categories / traits. Mainly because it was used this way to tag metadata in the fine-tune. (Kalmarr)

# Capitalization
(various)\
Capitalization matters! Words can be different [tokens](https://naidb.miraheze.org/wiki/Detailed_Concepts#Tokens) depending on how they are capitalized. In general you want to use lowercase variants of words for Lorebook entries, memory, A/N, stage instructions, etc. Simply because these should be the variant that the AI has the most training on and hence "understands" better. Exceptions are words where the capitalized variant is more common (names, countries , etc.). In some cases, meta-data tagging in the fine-tune can also make the capitalized variant more useful than the lowercase variant (`Fantasy` seems to get better results in A/N than `fantasy` for example). These exceptions have to be discovered through experimentation.