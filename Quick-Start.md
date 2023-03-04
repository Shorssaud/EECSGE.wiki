## Quick Start

So you want to get started? Here is a basic implementation.
```
#include <SFML/Window.hpp>
#include <EECSGE/Graphics.hpp>
#include <EECSGE/Core.hpp>

eecsge::Coordinator gCoordinator;

int main()
{
    gCoordinator.Init(); // Initialize the coordinator

    gCoordinator.RegisterComponent<eecsge::RigidBody>();
    gCoordinator.RegisterComponent<eecsge::Drawable>();

	// register the systems to the coordinator

	drawSystem = gCoordinator.RegisterSystem<eecsge::DrawSystem>();
	animationSystem = gCoordinator.RegisterSystem<eecsge::AnimationSystem>();

	// set the signature of the systems

	eecsge::Signature Dsignature;
	Dsignature.set(gCoordinator.GetComponentType<eecsge::Drawable>());
	Dsignature.set(gCoordinator.GetComponentType<eecsge::RigidBody>());
	gCoordinator.SetSystemSignature<eecsge::DrawSystem>(Dsignature);

	eecsge::Signature Asignature;
	Asignature.set(gCoordinator.GetComponentType<eecsge::Drawable>());
	gCoordinator.SetSystemSignature<eecsge::AnimationSystem>(Asignature);

    // create the entities
    eecsge::Entity entity = gCoordinator.CreateEntity();
    
    // add the components to the entities
	sf::Texture entity_texture = new sf::Texture();
	sf::Sprite entity_sprite = sf::Sprite(*entity_texture);
    int entity_rect_width = 380;
    int entity_rect_timer = 0;
    int entity_rect_frames = 1;
    sf::IntRect entity_rect = sf::IntRect{{0, 0}, {entity_rect_width, 150}};
    entity_sprite.setTextureRect(entity_rect);
    sf::Clock entity_rect_clock;

    gCoordinator.AddComponent(entity,
        eecsge::RigidBody{
            .position = sf::Vector2i(100, 100),
            .velocity = sf::Vector2f(0.0, 0.0),
            .acceleration = sf::Vector2f(0.0, 0.0),
            .bounds = sf::Vector2f(100.0 + entity_sprite.getGlobalBounds().width,
                                    100.0 - entity_sprite.getGlobalBounds().height),
            .rotation = sf::Vector2f(0.0, 0.0),
            .scale = sf::Vector2f(1, 1)
        });
    gCoordinator.AddComponent(entity,
        Drawable{
            entity_texture,
            entity_sprite,
            entity_rect,
            entity_rect_clock,
            entity_rect_timer,
            entity_rect_width,
            entity_rect_frames,
            false
        });

    sf::Window window(sf::VideoMode(800, 600), "My window");
    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }
        drawsystem->Update();
    }
}
```

First, we start off by importing two modules from the EECSGE, the Graphics and the Core, then we initialize the Coordinator, our main class which contains all of the ECS (entity component system). We then Register the rigidbody component, and the drawable component so that our coordinator can access them. We register the drawSystem, and give it a signature so that the coordinator knows on which entities to run the system.

After all that, we begin creating our first entity with gCoordinator.CreateEntity(). we then instantiate a texture (This can be any picture) using the sfml library. (If you aren't familiar with sfml in c++, I would suggest doing some work with it before continuing (https://www.sfml-dev.org/learn.php) after creating a few variables, we assign two components to the entity. 

We then create a RenderWindow and a basic while loop allowing us to close it, and update the drawsystem each frame with drawsystem->Update() which draws all the entities which need to be drawn.

With all that you now have a basic use case of the EECSGE!

Now that you know how to Copy and Paste, maybe you want to do a little more :)

[**What Is an ECS?**](https://github.com/Shorssaud/EECSGE/wiki/What-is-an-ECS%3F)