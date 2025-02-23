# Branching Strategy Guidelines
### Branching
* When starting work on a task, create a new branch off of whatever base you will be altering
* Do not have more than one person changing a given branch at the same time
* When making code, push consistently to origin (the online version of the branch), even if the code doesn't work properly, we have our own branches so we can mess with the code as much as we need, and this way other people can see where we are at
* Do not directly alter the develop or main branches unless you are adding documentation, making a branch takes barely any time and it allows us to revert the changes much more easily if something breaks unexpectedly
* Name branches after the task you are trying to solve with them, whether that be the name of the feature, user story, tests for a feature, etc. You can include your name too if there’s multiple people doing the same thing
### Merging
* When merging, get at least one other person to okay the change, even if there aren’t any conflicts, we just want to keep everyone up to speed
* If there are conflicts, go one of two ways
    1. If you know exactly which version to go with, explain it to someone else and if they give you a thumbs up then go ahead
    2. If you don’t know, make copies of the branches being merged and try to resolve the conflicts there, so that the originals are fine (e.g. branch1 conflicts with branch2, so make branch1copy and branch2copy and merge into branch1copy where you resolve the conflicts and see if it still runs ok)

