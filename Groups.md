# Intro
Ah shit. I forgot about groups. Okay here's a quick rundown. Entities store components. Groups store entities with a certain set of components. Systems act on those entities. Sometimes the systems act on groups of entities. Ya know what? I was just thinking that without groups, a lot of the systems would not know what entities to act on. Maybe groups are the real heroes here... Anyway, on to the groups!

## Retrieving a group

Our pesky scene that we created back on the first page is back. We can't have groups without a scene. Also we don't make the groups, we ask the scene nicely for the groups like this.

```c#
scene.GiveMeAGroup().WithName("main").Please();
```

Then if the scene is feeling up to it, it _might_ give you the group. They're moody sons of bitches so who knows...

Haha just kidding. 

## Retrieving a group

```c#
Group g = scene.GetGroup(new Matcher().Of<Position>());
```
Okay so a few things here. Obviously the GetGroup function returns our group, but what the hell is this **Matcher** thing? A matcher does exactly what it sounds like. Matches. If a scene contains an entity with a **Position** component it will now be added to this group. Also any new entities that get created with a **Position** component will be added. Let's do a quick run down on what **Matchers** can do.

## A quick run down on what **Matchers** can do

### Of<>
You can match entities containing one component
```c#
new Matcher().Of<Position>();
```
This will match all entities that have at least a **Position** component, possibly more components.
We could have an entity that has **Position**, **Texture** and **Health** components and this matcher would still match with it. 

### AllOf
You can match entities containing all selected components
```c#
new Matcher().AllOf(typeof(Position), typeof(Texture));
```
Now this matcher would only match if, you guessed it, the entity had both a **Position** and **Texture** component.

### NoneOf
You can match entities containing none of the selected components
```c#
new Matcher().NoneOf(typeof(Position), typeof(Texture));
```
Now this matcher would only match if, you guessed it, the entity had neither a **Position** and **Texture** component.

### AnyOf
You can match entities containing any of the selected components
```c#
new Matcher().AnyOf(typeof(Position), typeof(Texture));
```
Now this matcher would only match if, you guessed it, the entity had either a **Position** or **Texture** component (or both).

### Chaining
You can also chain the calls for more complicated stuff
```c#
new Matcher().AllOf(typeof(Position), typeof(Texture)).NoneOf(typeof(Health));
```
I'm sure you could figure out what this does but I'm gonna tell you anyway.
- If we had an entity with components of **Position**, **Texture**, and **Bullet**, would it match? Well of course.
- If we had an entity with components of **Position**, **Texture**, and **Health**, would it match? Well of course not.

Keep in mind Of<Position> is essentially just a shorter way of saying AllOf(typeof(Position)), meaning that you can chain calls on top of it as well. Okay now onto [[systems]]!