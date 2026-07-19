Python: https://github.com/herougo/HearthstoneSimulator/blob/main/hearthsim/game/hearthstone_game.py

C#: https://github.com/herougo/ExperimentationMonoRepo/blob/main/csharp_projects/HearthstoneSimulatorConsole/HearthstoneGameModel/Game/HearthstoneGame.cs

Cons

- Where logic is put is rather arbitrary. For example, I programmed "create_card_and_add_to_hand" and "attack" into the HearthstoneGame class, since it needed the HearthstoneGame state, and there seemed to be no better home for it.
- How parts of the state are accessed is coupled to the effect implementation (suppose we want to move the state internals).

After pondering OOP, I thought game functionality should be implemented using the following.

- state classes (minimal logic)
- static class methods (no state)

For example, HearthstoneGame would be the root, nested, and serializable object, and passed along to any effect as an argument. Effect implementation classes have some methods to implement the effects, but HearthstoneGame should basically be a dumb container of state.

Given the nested class structure, "attack" touches multiple parts of the structure (GameMetadata, UIManager, EffectManager, etc). It doesn't belong to any particular class, but the structure as a whole. Therefore, I think it makes sense to separate the "actions" from the state classes in this case.

Static methods take in a HearthstoneGame and parameter(s), and perform the desired operation, having full read/write access to HearthstoneGame internals. One may argue for encapsulation for safety, but the diversity of effects is high and unpredictable. Here are some examples of static classes.

- HgComponentGetter: don't use HearthstoneGame field paths directly to get a resource, use a getter method
- HgActionPerformer: for "attack", "end game", etc

What about logging, etc? 

- store it with the HearthstoneGame?