## Architecture

![architecture](https://github.com/RomanBuhaitsov/lightweight-game-engine/blob/main/Documentation/architecture.png)

Every component has only one responsibility - such as I/O, sound management, physics or rendering engine. It follows the SRP - single responsibility principle.
The game engine is using message bus to interact between different components. This approach makes the system easily scalable - every component emits messages, which can be consumed by subscribers and perform some action. Calling other components directly would limit the scalability of the system. Moreover, dependency tree would greatly grow and the code would be a lot harder to maintain.

