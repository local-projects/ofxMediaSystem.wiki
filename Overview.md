# Overview
ofxMediaSystem is a flexible data structure for generically composing data and logic in openFrameworks applications that require many different states of operation. 
```c++
using namespace mediasystem;
SceneManager mSceneManager; 
...
//create new scene
std::shared_ptr<Scene> scene = mSceneManager.createScene<Scene>("myScene");

//create an empty entity
EntityHandle entityHandle = scene->createEntity();

//entities and their components are accessed through weak_ptr's
//the user should not store the contained shared_ptrs directly
auto entity = entityHandle.lock();

//by default, entities contain an ofNode component for managing position and an EntityGraph component for managing transform hierarchy
//these default components can be accessed through pass through interfaces on the Entity class
entity->setPosition(windowCenter.x, windowCenter.y, 0.f);

//define a new component
struct SomeData {
    SomeData(float _speed):hitCount(0),speed(_speed){}
    int hitCount;
    float speed;
};

float speed = 10.f;
std::weak_ptr<SomeData> componentHandle = entity->createComponent<SomeData>(speed);

//there's a default method for drawing things to the screen by creating a LayeredRenderer system.
scene->createSystem<LayeredRenderer>(*scene);

//the LayeredRenderer will listen for any component wrapped in a Drawable<typename T> template.
//the template argument must fit the drawable concept by having a "void draw()" method
struct DrawText {
    DrawText(std::string m, glm::vec2 pos):message(std::move(m)),position(std::move(pos)){}
    std::string message;
    glm::vec2 position;
    void draw(){
        ofDrawBitMappedString(message, position.x, position.y);
    }
};

entity->createComponent<mediasystem::Drawable<DrawText>>("Hello World", glm::vec2(10,10));

mSceneManager.initScenes(); //will emit Init and PostInit events in ALL current scenes.
mSceneManager.changeSceneTo(scene); //will cause scene to 'transition in'
...
//will emit update event in the current scene
mSceneManager.update();

...
//will emit draw event in the current scene
mSceneManager.draw();
```

## Scenes
In ofxMediaSystem these states are known as 'scenes'.  A scene will house all the objects and logic for given state of the application.  Scenes can be extended through inheritance, leveraging the optional virtual interface, or via a delegate system that mirrors the virtual interface, allowing application logic to hook into the scene at any point during runtime.  Though a single scene, can be used on its own, 
 
For maximum flexibility, ofxMediaSystem makes extensive use of [type-erased function delegates](https://www.codeproject.com/Articles/1170503/The-Impossibly-Fast-Cplusplus-Delegates-Fixed).  