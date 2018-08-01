# Personas
A **persona** is a class which describes an actor; essentially a reusable template for creating them. A persona provides the actor's **name** and may also provide a set of **[abilities]** which the actor should always have.

[abilities]: MakeupOfAScreenplayTest#Abilities

## Example
Here is a sample persona. It describes an actor who should use the name "Matthew" and who has a (fictitious) ability to solve maths puzzles.

```csharp
using CSF.FlexDi;
using CSF.Screenplay;
using CSF.Screenplay.Actors;

public class Matthew : Persona
{
    public override string Name => "Matthew";

    public override void GrantAbilities(ICanReceiveAbilities actor,
                                        IResolvesServices resolver)
    {
        actor.IsAbleTo<SolveMathsPuzzles>();
    }
}

```

In your own implementation you may grant the actor whichever abilities they should have. Abilities may be directly created or resolved from **dependency injection** via the provided instance of `IResolvesServices`.

## Usage
Both [the **Cast** and **Stage**] support the use of personas to get actors.

Sticking with the example above:

```csharp
var matthew = cast.Get<Matthew>();
```

[the **Cast** and **Stage**]: TheCastAndStage

**ICast.Get** is always safe to use. The cast will only create the actor if they do not already exist.