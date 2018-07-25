# Intro

Okay so far we've talked about **entities** and **components** but on their own they really don't do anything. That's where systems come in. So really I guess you could say systems are the _**REAL**_ heroes of this story. Let's take a look!

## Types of systems

There are four basic types of systems: Initialize, Execute, Reactive, GroupExecute. The basic ones are the Initialize and Execute systems. All they do is, uhh, initialize and execute stuff. Let's talk about them first.

### Initialize Systems

When a scene loads, it'll call the Initialize function on all of the Initialize systems. Here's what one might look like in the wild:
```c#
public class WildInitSystem: IInitializeSystem 
{
   public void Initialize()
   {
   /* do initializy things here */
   }
}
```
Not too complicated.

### Execute Systems

When a scene runs, it'll call the Execute function on all of the Execute systems. Here's what one might look like in the wild:
```c#
public class WildExecSystem: IExecuteSystem 
{
   public void Execute()
   {
   /* do executey things here */
   }
}
```
Really they're the exact same except an Initialize system runs at scene startup and an Execute system runs throughout the scene's life, or at least while the game is still updating it.

### GroupExecute System

This is where they get a little more complicated. While writing some of the basic stuff I found myself using an Execute system and always storing a group, iterating over the entities in the group, and performing some action on them. Thus, the GroupExecute system was born. Here's one:

```c#
public class BasicPositionGroupExecute: GroupExecuteSystem
{
    public BasicPositionGroupExecute(Scene s) : base(s) {}
    public override Matcher GetMatcher()
    {
        return new Matcher().Of<Position>();
    }
    public override void Execute(Entity entity)
    {
    /* Do some cool stuff with an entity that we know has a position component */
    }
}
```

So first of all, notice that we must give this system a scene. That's because, remember, the scene controls the groups. Us peasants don't simply have access to those, so we must ask our lovely scene for them. Also notice that we have this **GetMatcher** method. That's how our scene knows what group to grab us. Now our system will perform it's Execute method on all entities within the Position group. Cool.

### Reactive System

This one is pretty darn neat if you ask me. I didn't come up with the idea, if you look at the two ECS's that this is based off of on the front page, you'll see something very similar. Anyway, a reactive system allows you to tell a scene that you want to act upon all entities with **Position** components, _but_ I only care about the entity if that **Position** component has been added to the entity or has been updated. 
```c#
public class BasicPositionReactiveSystem : ReactiveSystem
{
    public BasicPositionReactiveSystem(Scene s) : base(s){}
    protected override Matcher GetMatcher()
    {
        new Matcher().Of<Position>();
    }
    public override void Execute(IEnumerable<Entity> entities)
    {
    /* Now we can loop through all the entities that have a Position component
       and the Position component has been updated in some way */
    }
}
```
Neato.