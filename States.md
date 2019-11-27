# State & Manager

A `State` is defining a gameplay or a step in the game. Every different screen type in a game is a State.

As a sample, we can enumerate the kind of states composing a traditional 2D platform game:

- the title screen,
- the menu screen to choose to create a game party, or continue an existing one,
- the play screen, the game itself,
- the inventory screen where player manages his items,
- the pause screen, accessing some quick menu entries to resume or quit the party game.

I think you're got it ;)

A State interface will define a contract to an implementation.
As soon as you will get more than one State, you will need a manager to switch gracefully between them.

## State interface

The state interface is the ring to rules them all, a contract to switch easily from one state to another. 
To achieve this goal, the interface must define what are the necessary game operation like manage input, update the state, and some specific rendering processing.

```java
public interface State {

  String getName();

  void initialize(Game g);
  void load(Game g);
  boolean isLoaded();
  void onFocus(Game g);
  void lostFocus(Game g);
  void dispose(Game g);

  void input(Game g);
  void update(Game g, float elapsed);
  void render(Game g, Renderer r);

  void addObject(GameObject go);
  void addAllObject(Collection<GameObject> objects);
  void removeObject(GameObject go);
  void removeObject(String name);
  void removeFilteredObjects(String nameFilter);
}
```

Diving into the interface signature, you will recognize some of the methods coming from the Game class itself, to answer to the famous trio "input, update,render". And others are useful to manage the state life-cycle from instantiating (initialize, load and activate) to release it (dispose).

Each of those methods receive the parent Game object to access easily to all systems. In a next chapter we will cover how to access systems throw a dedicated object manager.

## AbstractState

As we have already describe it, some methods processing from one state to another are common and standard. We won't ^re^code each time the same thing, so we are going to create an abstract class to support the state life-cycle management.

The base class of all state's implementations will provide operational mechanism to the State manager to initialize, switch, and release resources, but also to delegate the inputs, updates and renders to each implementation correspond to each state and game-play.

```java
public abstract class AbstractState implements State{
	/*---- Attributes for a State ----*/
	protected Game game;
	protected String name;
	public Map<String, GameObject> objects = new ConcurrentHashMap<>();

	public AbstractState() {...}
	public AbstractState(Game g) {...}


	/*---- State Lifecycle management ----*/
	@Override
	public abstract void initialize(Game g);
	@Override
	public abstract void load(Game g);
	@Override
	public void activate(Game g) {...}
	@Override
	public void onFocus(Game g) {...}
	@Override
	public void lostFocus(Game g) {...}

	/*---- Processing state game ----*/
	@Override
	public abstract void input(Game g);
	@Override
	public abstract void update(Game g, float elapsed);
	@Override
	public abstract void render(Game g, Renderer r);
}
```

Those are mandatory attributes and methods.

2 groups are clearly identified:

1. Life-cycle management,
2. State game processing.

But to be easy to manage, we will need more operation around `GameObject` management, so let's add more methods :

```java
  /*---- Objects management ----*/
  public void addObject(GameObject go) {...}
  public void addAllObject(Collection<GameObject> objects) {...}
  public void removeObject(GameObject go) {...}
  public void removeObject(String name) {...}
  public void removeAllObjects(List<GameObject> objectsToBeRemoved) {...}
  public void removeFilteredObjects(String nameFilter) {...}
  public Camera getActiveCamera() {...}
  public Map<String, GameObject> getObjects() {...}
```

And to implement common behaviors on some user interaction, like intercepting key pressed event, we will need to implement some user key input listener. let's implement the `KeyListener` interface in our `AbstractState`:

```java
public abstract class AbstractState implements State, KeyListener{
  ...
  /*---- KeyListener implementation ----*/
  @Override
  public void keyTyped(KeyEvent e) {...}
  @Override
  public void keyPressed(KeyEvent e) {...}
  @Override
  public void keyReleased(KeyEvent e) {...}
}
```

