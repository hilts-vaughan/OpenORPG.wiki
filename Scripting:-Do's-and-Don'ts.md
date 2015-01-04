# Scripting: Do's and Don'ts
Scripting is really powerful in OpenORPG and will let you do a lot of crazy things. In fact, at the time of writing not a lot of stuff is actually run in a sandbox of any sort. This lets scripts do anything the game code can do and a lot of other crazy stuff. Since this is possible, you can fall into a lot of pitfalls and do a lot of stuff that might give you trouble down the road. The developers of OpenORPG are always looking for ways to optimize this experience, but issues will always exist. Before developing scripts for OpenORPG, consider the following:

## Do 

* Use some static constants for referencing player flags in scripts. For example, it might be tempting to do something like `player.SetFlag("FinishedTutorial", true)` and be done with it... but then if you ever need to change the flag name you're asking for some trouble. Instead, consider a static constant lookup class to make it read like this instead: `player.SetFlag(FlagNames.FinishedTutorial, true)`

## Don't

* Don't use reflection.  You're going to cost the server a lot of performance and risk interfering with things. Chances are you can find a way to do the things you want to do without breaking the API significantly. If not, file an issue.