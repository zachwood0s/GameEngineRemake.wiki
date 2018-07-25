# Intro

Okay so entities are cool and all but really all they do is store components... So really components are the heroes of this story. Let's take a look!

## A basic position component

So last time we had this mysterious **Position** component. Let's see what that might look like.
```c#
public class Position : IComponent
{
   public int X { get; set; }
   public int Y { get; set; }
}
```
So that's an extremely basic component. It has a X, a Y and can be added to an entity. But remember when we did this call:
```c#
entity.With<Position>()
```
Do you remember what type of interface I said the component needed to inherit? Oh you do? Okay cool so we can just skip this part. If you don't remember, don't worry! That entity page is still there and you can view it all you want! I'm not gonna spell it all out for you ya lazy piece of garbage. Okay, on to [[systems|Groups]]!