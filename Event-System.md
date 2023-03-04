The Event system we use is a sort of publish / subscribe system. It allows the developer to create what is essentially engine functions which efficiently keep items in memory. It's benefits are that:
* It saves cpu memory
* It can be run async
* It allows for a more modular functionality

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*MzyR8jd4FapJ1qTk50tRAQ.png)

Here is a small example diagram of how it works. In this example, the Combat System subscribes to the CollisionEvent, meaning that when The CollisionEvent is called, the Combat System runs. The Physics System then publishes a CollisionEvent, with the entities concerned to the event bus, which reroutes it to the subscribers which is just the Combat System.

To create and use events, they can be made outside the engine, and require a few steps. We will take a look at the Collision Event I created:
(OPTIONAL BUT HIGHLY RECOMMENDED) Id naming
```
namespace Events::Physics
{
    const EventId COLLISION = "CollisionEvent"_hash;
}

namespace Events::Physics::Collision
{
    const ParamId PLAYER = "PlayerCollisionEvent"_hash;
    const ParamId ENEMY = "EnemyCollisionEvent"_hash;
}
```

These assignments are the "class" of your event. here COLLISION is the id of the event to use it later. We hash it using a int hash so that each event is unique.
The second part contains two "parameters" which are the parameters used for the event
Define your event
```
void CollisionHandler(Event& event)
{
	std::cout << "Collision between " << event.GetParam<Entity>(Events::Physics::Collision::PLAYER) << " and " << event.GetParam<Entity>(Events::Physics::Collision::ENEMY)<< std::endl;
}
```

This is the Collision Event. It prints out a statement when two entities (here PLAYER and ENEMY) are colliding. We use the event method of GetParam to get the stored parameters as type Entity.
Use your event somewhere!
```
void CollisionManager::Update(Entity player, Entity entity1)
{
    auto &pdrawable = gCoordinator.GetComponent<Drawable>(player);
    auto &edrawable = gCoordinator.GetComponent<Drawable>(entity1);
    if (pdrawable.sprite.getGlobalBounds().intersects(edrawable.sprite.getGlobalBounds()))
    {
        Event event(Events::Physics::COLLISION);
        event.SetParam(Events::Physics::Collision::PLAYER, player);
        event.SetParam(Events::Physics::Collision::ENEMY, entity1);
        gCoordinator.SendEvent(event);
    }
}
```

This is the update function that is run every frame. It only checks for the collision of two entities. As you can see, it creates a collision event with the current parameters and immediately publishes it.