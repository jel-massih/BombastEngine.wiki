Bombast Engine supports both a Forward Rendering and Deferred Rendering Pipeline.

[D3DClass11](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Graphics3D/D3DClass.cpp) Handles most of the general D3D11 specific API logic

[StaticMeshShader](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Shading/StaticMeshShader.cpp) Handles initializing and managing the static mesh shaders.

[staticmesh_common.fxh](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Shading/Shaders/StaticMesh/staticmesh_common.fxh) Is the main pixel shader for staticmesh components. It contains methods for both the forward (PSMain) and differed (PSMainDeferred) pipelines

[DeferredRenderingManager](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Shading/DeferredRenderingManager.cpp) Manages the 2 G buffers for Diffuse and Normal

The renderer uses a scene graph to organize render-able entities. [Scene.cpp](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Graphics3D/Scene.cpp)