To prevent extensive calling across subsystems, a game event system is used to communicate between subsystems.

Events are created by inheriting [`BaseEventData`](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Events/EventManager.h), adding any additional data, serialization, or copy logic required by the event.
All events also need an `EventType` field defined with a GUID to be uniquely identified across the application.

To define callbacks for specific events, Bombast Engine uses the fastdelegate library. This allows a method to be bound to an existing event with the following code (In this example `GameSampleLogic::StartMoveUpDelegate()` will be called when the `EvtData_StartUp` event is emitted):
```c++ 
pEventManager->VAddListener(fastdelegate::MakeDelegate(this, &GameSampleLogic::StartMoveUpDelegate), EvtData_StartUp::sEventType);
```

* [`EventManager::VAddListener`](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Events/EventManagerImpl.cpp#L14) is used to register a listener delegate
* [`EventManager::VRemoveListener`](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Events/EventManagerImpl.cpp#L31) is used to remove a registered listener delegate
* [`EventManager::VTriggerEvent`](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Events/EventManagerImpl.cpp#L53) emits a given event **immediately** to all listeners
* [`EventManager::VQueueEvent`](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Events/EventManagerImpl.cpp#L72) emits a given event next [`EventManager::VUpdate`](https://github.com/jel-massih/BombastEngine/blob/master/Engine/Source/Events/EventManagerImpl.cpp#L131) (Allows to be aborted via `EventManager::VAbortEvent`)