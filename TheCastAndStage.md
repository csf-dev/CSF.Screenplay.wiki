# TheCastAndStage

Two concepts exist in Screenplay which exist to help manage **[Actors]**, these are the **Cast** and the **Stage**.

[Actors]: MakeupOfAScreenplayTest#Actors

## Which should I use?
The cast and the stage are both used for the same purpose: they manage and provide access to the actors which are participating in the current test. *It's strongly recommended to use one of them* in every test scenario. It's unlikely though that you will ever need both in the same test. Which to use depends largely on how your test logic is structured, usually dependant upon your chosen test framework.

If your top-level C# test logic is contained exclusively (or nearly exclusively) within a single method then the **Cast** is likely more appropriate to your needs. This would be the case if your tests are written using [NUnit] or another testing framework which is based upon 'test methods'.

On the other hand, if your top-level C# test logic is spread across many methods in a number of classes then you will probably find the **Stage** to be more useful. This is expected if your test logic is organised into *bindings* which are executed by a higher level language, such as with [SpecFlow].

[NUnit]: http://nunit.org/
[SpecFlow]: http://specflow.org/

## The Cast
The cast is a per-test-scenario registry of all of the actors involved in that scenario. Actors are created using and are retrieved from the cast.

The cast is most useful when you always know exactly which actor you want to retrieve.

### Features of the cast
* Facilitates **dependency injection** when granting abilities to actors as they are created
* Wires actors up to Screenplay's **reporting** mechanism as they are created
* Gets specific actors by **name** or **[persona]**

### Using the cast
The cast is automatically registered in Screenplay's [dependency injection] for you. You may get an instance via the type **[CSF.Screenplay.ICast]**.

[CSF.Screenplay.ICast]: https://github.com/csf-dev/CSF.Screenplay/blob/master/CSF.Screenplay/ICast.cs

## The Stage
The stage, like the cast, also manages instances of actors and ensures that they are not duplicated. The stage differs in that it operates with a concept of 'the current actor'. This is referred to as the actor who is **in the spotlight**. Using the stage you will often retrieve *whichever actor is in the spotlight* without needing to know precisely which actor that is.

In practical terms - applied to a SpecFlow step - this would allow the use of 'passive voice' (he/she/they) in specifications. Using the example below, the binding for the first step would *shine the spotlight* on the actor "Joanne" (such as by persona). The binding for the second would get whichever actor is in the spotlight.

```
Given Joanne has logged into the app
 When she buys some groceries
```

### Features of the stage
* Facilitates **dependency injection** when granting abilities to actors as they are created
* Wires actors up to Screenplay's **reporting** mechanism as they are created
* Gets actors based on their **[persona]** or by their being in the spotlight

### Using the stage
The stage is automatically registered in Screenplay's [dependency injection] for you. You may get an instance via the type **[CSF.Screenplay.IStage]**.

[CSF.Screenplay.IStage]: https://github.com/csf-dev/CSF.Screenplay/blob/master/CSF.Screenplay/IStage.cs

[persona]: Personas.md
[dependency injection]: DependencyInjection.md