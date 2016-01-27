The solution is divided into projects that reflect the overall architecture of the engine

| Projects       | Builds (Windows)        | Description|
| -------------  |:-------------:|:-----:|
| BombastEngine  | BombastEngine.lib | Core Bombast Engine Static Library|
| BombastPhysics | BombastPhysics.lib | [Bombast Physics](https://github.com/jel-massih/BombastPhysics) Static Library |
| BombastEditor  | BombastEditor.exe | Bombast Editor Application |
| GameSample     | GameSample.exe | Sample gameplay |

When a new Game Project needs to be created, the executable can link against the BombastEngine static library and utilize the full power of Bombast Engine.

***

When a game running on Bombast Engine starts up it:
