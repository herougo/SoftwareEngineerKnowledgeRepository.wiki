Python: https://github.com/herougo/HearthstoneSimulator/blob/main/hearthsim/game/hearthstone_game.py

C#: https://github.com/herougo/ExperimentationMonoRepo/blob/main/csharp_projects/HearthstoneSimulatorConsole/HearthstoneGameModel/Game/HearthstoneGame.cs

Cons

- Where logic is put is rather arbitrary (HearthstoneGame-level)
- How parts of the state are accessed is coupled to the effect implementation (suppose we want to move the state internals).

After pondering OOP, I thought game functionality should be implemented using the following.

- state classes (minimal logic)
- static methods methods (no state)

For example, HearthstoneGame would be the root, nested, and serializable object, and passed along to any effect as an argument. Effect implementation classes have some methods to implement the effects, but HearthstoneGame should basically be a dumb container of state.

Static methods take in a HearthstoneGame and parameter(s), and perform the desired operation, having full read/write access to HearthstoneGame internals. One may argue for encapsulation for safety, but the diversity of effects is high and unpredictable. Here are some examples of static classes.

- HgComponentGetter: don't use HearthstoneGame field paths directly to get a resource, use a getter method
- HgActionPerformer: for "attack", "end game", etc

What about logging, etc? 

- store it with the HearthstoneGame?