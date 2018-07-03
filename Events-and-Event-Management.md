# Event Subsystem

## Events
All events in ofxMediaSystem derive from `IEvent` which enforces that all events have a `mediasystem::type_id_t getType()` method.  The user must guarantee that the returned result from `getType()` is unique.  There is a convenience wrapper for automatically overriding the IEvent class with a unique type identifier.  `mediasystem::Event<typename myEventType>`. Which uses the user provided type to create the unique identifier.
```c++
class MyImportantEvent : public mediasystem::Event<MyImportantEvent> {
   public:
   ...
};
```
There are a number of built-in events (some global and most scene-local). 
Scene Local Events: 
* `Init` - dispatched each time `SceneManager::initScenes()` or `Scene::notifyInit()` is called.  Used for initializing data, loading resources, creating and populating entities etc.
* `PostInit` - dispatched each time `SceneManager::initScenes()` or `Scene::notifyPostInit()` is called.  Used for second stage initialization where dependencies can be resolved between scenes or systems.
* `Update` - dispatched each time `SceneManager::initScenes()` or `Scene::notifyUpdate()` is called.  Used for updating the state of scenes, systems and (in some cases) components
* `SceneChange` - `SceneManager` is adds its own delegate to each scene this event is dispatched by one scene 
* `TransitionIn` - dispatched each time `SceneManager::changeSceneTo(Scene&)` is called or a , `TransitionInComplete`,`TransitionOut`, `TransitionOutComplete`, `TransitionUpdate`, `Shutdown`, `Reset`

## Event Handlers



## Deleagates
ofxMediaSystem makes extensive use of [type-erased function delegates](https://www.codeproject.com/Articles/1170503/The-Impossibly-Fast-Cplusplus-Delegates-Fixed).  These concept of these delegates is borrowed from c# and .NET. 

## Event Managers
An ofxEventManger is a class that supports both single and multithreaded event queueing and immediate event triggering which will dispatch events to any added event delegate.  They expect a delegate signature of `mediasystem::EventStatus(const mediasystem::IEventRef&)`

## Global Event Manager
