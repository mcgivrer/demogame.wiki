A `State` is defining a gameplay or a step in the game. Every different screen type in a game is a State.

As a sample, we can enumerate the kind of states composing a traditional 2D platform game:

- the title screen,
- the menu screen to choose to create a game party, or continue an existing one,
- the play screen, the game itself,
- the inventory screen where player manages his items,
- the pause screen, accessing some quick menu entries to resume or quit the party game.

I think you're got it ;)

## State interface

The state interface is the ring to rules them all, a contract to switch easily from one state to another. 
To achieve this goal, the interface must define what are the necessary game operation like manage input, update the state, and some specific rendering processing.

```java
public interface State{
  String getName();
  int initialize(Game g);
  void load(Game g);
  void activate(Game g);
  void input(Game g);
  void update(Game g, double elapsed);
  Void render(Game g, Graphics2D g);
  void dispose(Game g);
}
```

Diving into the interface signature, you will recognize some of the methods coming from the Game class itself, to answer to the famous trio "input, update,render". And others are useful to manage the state lifecycle from instantiating (initialize, load and activate) to release it (dispose).

Each of those methods receive the parent Game object to access easily to all systems. In a next chapter we will cover how to access systems throw a dedicated object manager.

## AbstractState

As we have already describe it, some methods processing from one state to another are common and standard. We won't recode each time the same thing, so we are going to create an abstract class to support the state lifecycle management.

The base class of all state's implementations will provide operational mechanism to the State manager to initialize, switch, and release resources, but also to delegate the inputs, updates and renders to each implementation correspond to each state and gameplay.

```java
public class AbstractState {
  String name;
  ...
}
```