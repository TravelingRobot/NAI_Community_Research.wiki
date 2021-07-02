You can use [] in your input to give "instructions" to the AI\
```[describe:a gun fight;]```
* More experiments by Cass let me believe that it might be most useful to think about these as "stage instructions" like you would see them written out in a play just before a scene

# List of confirmed commands for director notes (Monky, GruntBull, Cass)
* [ SETTING: ] 
    * to describe the situation that the following scene will play in, although sometimes it might steer strongly towards a "play-like" writing style?
* [ Input: ...]
* [ Action: ...]
* [ Setting: ...]
* [ Event: ...]
    * very strong, *but* might not always have the AI describe the event, instead the AI might assume it happened. 
    * I had some limited success in doing an empty line and then ```[ Describe the event in future tense]``` (definetly needs more testing though)
        ```
        
        [ Next, 3 men will barge in and will try to abduct Max]
        ```
* [ Describe: ...]
* [ POV: ...]
* [ Do: ...]
    * also see below, might need protagonist
* [ Say: ...]
    * weaker than the rest, but works. Also see below, might need protagonist

# Director's note for a COYA style (Rando)
You can also use this to mimic AID's COYA style with [say/do: Your text] - no awful AID fine-tune necessary! (e.g.: ```[ say: "Hello how are you doing"]```, ```[ do: Smash in the door]```)
This might be reinforced with the following in memory:
```
[ Rewrite Input text in prose and the story continues.]
[ Rewrite Say text in dialogue and the story continues.]
```
(also see the "Input Enhancer" scenario under the featured scenarios)