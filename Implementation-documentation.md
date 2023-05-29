## Implementation documentation

## 1. Interacting with `MessageBus`
## 2. Creating levels with `LevelBuilder`
## 3. Creating new game objects

## 1. Interacting with `MessageBus`

The message bus is a crucial class that facilitates communication among various components within the engine. To mitigate dependency issues, each component emits and receives events, allowing other components to read and respond accordingly. This functionality is achieved through the implementation of the MessageBus class:
The primary objective of this C++ package's architecture is to facilitate seamless extensibility. The design aims to simplify the process of incorporating new functionalities while minimizing concerns related to dependency management and preventing circular dependencies.  

```
class MessageBus {
private:
  std::vector<BusNode*> receivers;
  std::queue<Message> messages;

public:
  MessageBus();
  ~MessageBus();

  void addReceiver(BusNode *receiver);

  void sendMessage(const Message &message);

  void notify();

  void removeReceiver(BusNode* receiver);
};
```

The MessageBus serves as a central component responsible for managing component orchestration and event propagation. To incorporate a component into the message bus, the addReceiver method must be employed, requiring a parameter of type BusNode. The BusNode interface is defined as follows:

```
class BusNode {
public:
  BusNode(MessageBus *messageBus);

  virtual void update();

  void operator()(const Message& message);

  ~BusNode();

protected:
  MessageBus *messageBus;

  void send(const Message &message);

  virtual void onNotify(const Message &message) {}
};
```

The BusNode interface presents three methods: update, send, and onNotify. 
- `update` method enables the component to update its internal state. For instance, an IOManager component may gather pending keypress events and transmit appropriate events to other components. 
- `send` method is responsible for dispatching a Message object to the message bus, which subsequently propagates it to other BusNodes. - `onNotify` method determines the specific events handled by a given component and defines its corresponding behaviour.

### Connecting to MessageBus
To incorporate a new component into the message bus, it is necessary to inherit from the BusNode class and implement the update() and onNotify() methods. Once these methods are implemented, the component is capable of receiving and sending events through the message bus.

To create a new event, each event is assigned a specific type. The event types are defined in the src/message_bus/message_event.h file. To add new events, simply extend the enumeration in this file with the desired events.

## 2. Creating levels with LevelBuilder
The LevelBuilder class is responsible for building game levels by creating objects and configuring their properties based on JSON data.  

### Dependencies
The LevelBuilder class uses nlohmann-json liblary to parse JSON files.  

### Usage
LevelNuilder's main method, createFromJson() accepts path to JSON file as it's only argument and returns Level* pointer. It utilises various private builder methods, such as addAnimation() and addTile().  
In JSON file user can configure level and easily change various level objects such as player character, tiles or animations. User can use functions such as 'line' to allocate big amounts of objects. 


## 3. Creating new game objects
Each game object in the system inherits from the Entity class, which serves as the base class.  
The Entity class is defined as follows:  
```
class Entity {
private:
  EntityType entityType;
  std::map<ComponentType, Component*> components;
  std::string name;

public:
  void addComponent(Component* component);
  Component* getComponent(const ComponentType type);
  void update(const Uint64 gameTime);
  void draw();
  void destroy();
  const EntityType& getType() const;
  const std::string& getName() const;
  std::string entityInfo();
  Entity(EntityType entityType, std::string name);
  json to_json();
  ~Entity();
};
```

The Entity class acts as the base for all game objects, such as tiles, enemies, and collectibles. To define the behavior of an entity, traits need to be added. These traits are implemented as components, which can also interact with the MessageBus. For instance, to add a graphical representation to an entity, a SpriteComponent would be added.  

To simplify the creation of game objects, two classes have been implemented: EntityBuilder and EntityFactory. The EntityBuilder follows the builder design pattern and provides a versatile way to create an entity. It offers the following methods:  

```
class EntityBuilder {
private:
  Entity* entity;

public:
  EntityBuilder(EntityType entityType, std::string name);
  ~EntityBuilder();
  EntityBuilder* reset();
  EntityBuilder* addPhysics(PhysicsComponent* physicsComponent);
  EntityBuilder* addSprite(SpriteComponent* spriteComponent);
  EntityBuilder* addSpritePhysics(SpritePhysicsHandler* spritePhysics);
  Entity* getEntity();
};
```

To create an entity using the EntityBuilder, simply use the addPhysics, addSprite, and addSpritePhysics methods to add traits to your game object.  

Alternatively, a simpler way to create game objects is provided through the EntityFactory class, which includes several methods for creating pre-configured game objects, such as tiles, players, animations, and coins.  
The EntityFactory class is defined as follows:

```
class EntityFactory {
public:
  enum EntityFactoryType {
    ENTITYFACTORY_PLAYER = 0,
    ENTITYFACTORY_TILE,
    ENTITYFACTORY_COIN,
    ENTITYFACTORY_MAX
  };

  static const std::string& EnumToString(EntityFactoryType type);

  static Entity* createTile(int pos_x, int pos_y, SDL_Texture* texture, MessageBus* message_bus);
  static Entity* createPlayer(int pos_x, int pos_y, SDL_Texture* texture, MessageBus* message_bus);
  static Entity* createAnimation(int pos_x, int pos_y, SDL_Texture* texture, MessageBus* message_bus, int animation_speed, const std::initializer_list<Uint16>& numFrames, std::string track_title, int width, int length);
  static Entity* createCoin(int pos_x, int pos_y, SDL_Texture* texture, MessageBus* message_bus);

private:
  static const std::string enumString[ENTITYFACTORY_MAX + 1];
};
```
Using the EntityFactory, you can create game objects with predefined configurations. Feel free to extend these methods to simplify the creation of game objects in your specific game.


