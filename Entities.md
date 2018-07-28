# Intro

The entity is the basic object for an ECS. In some cases an entity is just an index that points to array locations holding components. Not in this ECS. It's not really a _pure_ ECS but its sorta close so I'm gonna keep calling it that. Anyway, in this ECS the entity holds a list of components that it has. You can add, remove, update, and query these components. Without these entities, nothing would happen. So I guess you could say entities are the heroes of this story. Lets start with creating one of our "heroes".

## Creating an Entity

To create an entity we need a scene to add it to. We haven't talked about scenes yet but really all you need to know now is that a scene holds entities. For these examples consider that we have a scene called the very creative name of **scene**. Here's how to create an entity:
```c#
Entity entity = scene.CreateEntity();
```
Now at this exact moment you're thinking, "Wow. What a waste of time this wiki is. I could have figured that out! I can't believe someone actually took the time to write this piece of garbage." And you know what? You're right, but this is my piece of garbage and I like it. So on to adding components.

## Adding Components

Lets say we have a component called **Position**. We want an entity that has a position, because why not, so we need to add it to our entity. We can do something like this:

```c#
Position pos = new Position(10, 20);
entity.With(pos);
```

Now our entity has a position. Cool. Now what if we knew that our position component had a SetDefault function because it implemented the **IComponentHasDefault** interface? Well we could do this an arguably cleaner way.
```c#
entity.With<Position>();
```
Wow. Now you're thinking, "This is revolutionary. I can't believe I doubted this guy just a few seconds ago. I have NEVER seen anything like this". And you're right. This is some pretty cool shit. But really that's all there is to know about adding components. Onto removing!

## Removing Components

Ya do it like this:
```c#
entity.Remove<Position>();
```
**or**
```c#
Position pos = new Position(0, 0);
/* code n' stuff */
entity.Remove(pos);
```
Next!

## Updating Components

Now this is where it gets serious. We need to be able to change the values of our components somehow and if we do it like this:
```c#
/* Create component and add it to entity */
Position pos = new Position(0, 0);
entity.With(pos);

/* Change component all willy nilly like without respect for the entity */
pos.X = 300;
```
Everything will be broken and you'll be sad. We'll get into _why_ later but for now just know it's bad because you forgot an important part. The proper way is to use the fancy UpdateComponent functions. Here's one (assume we already did the component creation part):
```c#
pos.X = 300;                 // Ya got this part right!
entity.UpdateComponent(pos)  // Ya forgot this part ya dingus.
```
This will tell the entity and its friends that you made some changes to the Position component and they should react accordingly. But with this way it's pretty easy to forget to call the UpdateComponent function so I've been kind enough to add some others! You're welcome.

Here's another one:
```c#
entity.UpdateComponent((Position pos) => pos.X = 300);
```
Uh oh... We just threw in some fancy lambdas! Spooky stuff! Pretty much all this does is calls the function that you just passed in and then calls the regular UpdateComponent function. Nothing scary. With this though you can only do one component at a time and that would make you sad if you had to work that way so I graciously added some others to help you! Once again... You're welcome.

With two+ components:
```c#
entity.UpdateComponents(
    (Position pos, RandomComponentOne rand1) => 
    { 
        pos.X = 300;
        rand1.Property = "Woah";
    }
);
```
As of right now you can only go up to five (just cuz I'm lazy) but if there's a need to add more it's pretty easy. Onto the next thing!

## Getting Components

Sometimes you only need to read the component and not actually change it. You can do this by the pretty self-explanatory method named GetComponent. Call it like this:
```c#
Position retrievedPos = entity.GetComponent<Position>();
```
Now you have the component, but remember don't make any edits to it without calling the UpdateComponent function (unless of course you don't want to tell the entity about it... Which I can't think of a reason to ever do that but I'm sure someone will find one.)

You can also check to see if an entity has a component by using the, you guessed it, HasComponent function. Do it like this:
```c#
bool doesHas = entity.HasComponent<Position>();
```
Cool.
There's also a bunch of methods for checking if an entity is a _Match_ but we'll get into that later. This was pretty much the basics of entities. Congrats! You made it through the first of many horribly written wiki articles! Onto [[components]]!