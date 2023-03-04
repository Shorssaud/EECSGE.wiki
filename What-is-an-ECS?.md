## What is an ECS?
Simply put, instead of having object which inherit traits and have built-in traits, an ECS has entities which are just ID's and components which can be attached to each entity.

![](https://www.codeproject.com/KB/Articles/1216420/bh_comps.png)
## Why an ECS?
Compared to OOP (Object oriented programming) here are the benefits:

* ECS does not have inheritance issues 
* ECS is much cleaner in code and in use
* ECS is much more memory and cache efficient by not loading an entire object to update a part of it

## The Entity
The entity is simply and ID as it will hold nothing inherently, but it will have components attached to it.
`using Entity = std::uint32_t;`

## The Component
Each component is a structure with a small chunk of functionality
```
struct Transform
{
	Vec3 position;
	Float rotation;
	Vec3 scale;
}
```
And each component has a unique ID given to it
`using ComponentType = std::uint8_t;`

## The Signature
To track which components are attributed to a entity, we use a bitset which is very similar to a bool list but promotes the easy use of a bitwise comparison to see if a entity has all the components necessary for a system

For example: if we had Transform that has type 0, Vectorize of type 1, and Gravity of type 2, and a entity has Transform and Gravity, then it has the signature of 0B101 (bits 0 and 1 are set)
`using Signature = std::bitset<MAX_COMPONENTS>;`

## Entity Manager
The Entity Manager is in charge of distributing entity IDs and managing active and dead entities. We use a queue here to simplify the usage of ID's and re-assigning ID's which have no entities

## Component Array
We use a packed array in the form of an unordered map in order to keep our components mapped to our entities. In order to do this, we use another unordered map which acts as a conversion of index to the correct entity.
example:

Entities [ 1, N, N, 2, N, 3 ]
IndexToEntities [ 0, 3, 5 ]

Entity 1's data is stored in index 0
Entity 2's data is stored in index 3
Entity 3's data is stored in index 5

## Component Manager
Manages ComponentArrays when a component should be added or removed.

## Systems
A system is any functionality which iterates on a list of entities with a certain signature of components. I used a set as it was faster when parsing, inserting and erasing through than a list.
```
class System
{
public:
	std::set<Entity> mEntities;
};
```
example system:
```
for (auto const& entity : mEntities)
{
	auto& rigidBody = GetComponent<RigidBody>(entity);
	auto& transform = GetComponent<Transform>(entity);
	auto const& gravity = GetComponent<Gravity>(entity);

	transform.position += rigidBody.velocity * dt;

	rigidBody.velocity += gravity.force * dt;
}
```

## System Manager
The system manager keeps a record of registered systems and their signatures.

## The Coordinator
The coordinator allows to easily access all of the managers
