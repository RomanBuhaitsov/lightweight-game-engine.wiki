# Team Project  – 2D Game Engine

## Description
The goal of our project is to write a simple, fast and open-source 2D Game Engine, that would provide all tools and components necessary to code any type of a 2D game. We intend to separate the user from the low-level programming aspects of game development (such as direct interaction with the renderer) and create a beginner-friendly environment that will allow anyone with a basic knowledge of programming to make their very first game, thanks to a wide variety of useful interfaces.

## The interfaces we will provide include (but are not limited to):
- input/output management,
- rendering,
- audio system,
- entity physics and movement,
- generic entity types definitions (such as player, enemy, obstacle, floor) and their behaviors / interactions,
- game camera,
- sprites and their animations,
- level editor,
- customisable UI,
- tracking player's stats and saving game progress,
- keyboards and mouse settings,
- custom resolution and level map size,

In addition to that, we wish to maintain high flexibility, so that more advanced coders can write their own interfaces derived from ours and integrate existing third-party libraries and frameworks of their choice into our engine.

## Language, libraries and tools
Since we are still in early phases of the project, it is hard to determine what language we are going to code our engine in. As of now, our top picks are Java and C++. 
Should we decide on the former, we plan on using LWJGL (Lightweight Java Game Library) - a library providing bindings to various C libraries (such as OpenGL and OpenAL) in Java. The main advantages of Java are its versatility and popularity among beginners – obviously a huge consideration, given that we wish to create an easily accessible tool. The cross-platform aspect would also spare us a lot of headaches (as there would be no need for dozens of #ifdef's checking the OS).
However, an important fact to keep in mind is that C++ is definitely faster than Java and in case of more resource consuming components (e.g. advanced physics) it could make a tremendous difference when it comes to performance. As for C++, we are considering SDL (Simple DirectMedia Layer) – a library providing low-level access to audio, keyboard, mouse and graphics via OpenGL and Direct3D. Another library worth taking a look at is SFML (Simple and Fast Multimedia Library), which is certainly not as low-level as SDL – and that could be either an advantage or a disadvantage. 
As for graphical user interface, Qt library deserves a strong consideration for its versatility, cross-platform features and ease of injecting OpenGL rendering into Qt widgets.
Advanced game physics could be achieved using Box2D (or its Java port), as writing a custom physics engine (that does not boil down to simple box collisions) would be insanely time consuming and could very well be its own project.

## Documentation
We aim to document our engine to the best of our ability, making sure that there is no confusion about the use of any components or features and so that the user knows what exactly they are working with.

## Sample Game
The source code for a simple game project will be attached to our engine (and it will also serve as a demonstration for our university classes), giving the user a peak into how everything is to be set up, as we believe that it is crucial to provide practical examples for beginners and not have them rely on documentation alone. 

## Useful links
- Game Engine Concepts - https://hackernoon.com/build-a-game-engine-from-scratch-in-c
- Code a 2D Game Engine using Java - https://www.youtube.com/watch?v=025QFeZfeyM
- Lightweight Java Game Library - https://www.lwjgl.org/
- Simple DirectMedia Layer - https://www.libsdl.org/
- Simple Fast Multimedia Library - https://www.sfml-dev.org/
- Box2D - https://box2d.org/

## Team Members
- Norbert Wyszkowski
- Krzysztof Świątek
- Roman Buhaitsov