Resources are referenced and loaded from the Resource Cache using a Resource Handle.

Resource Loader classes are used to associate additional data/logic with a resource. (ex. [XmlResource.cpp](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Resources/XmlResource.cpp))

Resources can be preloaded using [ResourceCache::Preload](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Resources/ResourceCache.cpp#L449)

Resources can be loaded using [ResourceCache::Load](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Resources/ResourceCache.cpp#L256). The cache will need to hit the disk if the requested resource is not already in it.