Participating using the C#-Library is probably easiest as the rest of the logic is written in C# too.

# Steps to create a contest entry

In order to create a contest entry using C#, just follow these steps:

## 1) Create new console executable project

Create a project in Visual Studio which will compile into a console executable

## 2) Add NuGet packages
Add the package `WhampsChallenge.Library` to your project via NuGet.\
You should now have to new dependencies in your project: 
- `WhampsChallenge.Library`
- `WhampsChallenge.Shared`

![Sample of adding the library via NuGet](C-Sharp-NuGet.PNG)

![The relevant references added by NuGet](C-Sharp-References.PNG)

## 3) Create your player logic ("agent") for each level

The player logic for each level should go into a separate class.
Just make each of the classes implement `IAgent` and get its dependencies in the Constructor. See below for details on how to get dependencies in your constructor and on which dependencies the library automatically offers for you.

Start your actions when the `IAgent.Run()` method is called and you're good to go.

For a sample look at this [Agent](https://github.com/MarkusPalcer/WhampsChallenge/blob/master/Samples/CSharp/WhampsChallenge.SampleContestants/Level1.cs) from the samples.

## 4) Create a class that inherits `IContestEntry`

This class will be used to determine which agent should be used for which level. If the interface of two levels is the same, you could in theory use the same agent again as the communication between library and engine is done in JSON. This is not recommended though.

For a sample look at this [File](https://github.com/MarkusPalcer/WhampsChallenge/blob/master/Samples/CSharp/WhampsChallenge.SampleContestants/ContestEntry.cs) from the samples.

## 5) Bootstrap your application

In the main method of your application, create a `Bootstrapper` and run it.
The `Bootstrapper` class will take care of the communication protocol for you and run an agent once the game host wants it to run.

In order to create the `Bootstrapper` you will need to supply an instance of your `IContestEntry` implementation as well as an implementation of `ICommunicator`.\
To create the latter, use the static methods of the `Communicator` class. Here's a list of available `ICommunicator` implementations:

- Communication through STDIN and STDOUT\
  Use the result of `Communicator.FromConsole`. This is the most anticipated way of communication
- Communication through arbitrary input and output `Stream`s/`TextReader`s
  Use the result of one of the `Communicator.Create` overloads which take a combination of `Stream` and `TextReader` to specify input and output.

For a sample look at this [File](https://github.com/MarkusPalcer/WhampsChallenge/blob/master/Samples/WhampsChallenge.SampleContestantPipeExecutable/Program.cs)

# Getting dependencies

As I mentioned before, you can get your dependencies by just including them as constructor parameters:

```C#
    public MyAgent(WhampsChallenge.Library.Level2.Game game) ...
```

This will give your agent the game-interface for Level 2.

If you defined a class in your code, you can also just let the engine hand an instance over to you by adding it as constructor parameter:

```C#
    public MyAgent(Game game, MyHelperClass helper) ...
```

Check out the [PantherDI](https://github.com/MarkusPalcer/PantherDI), which is the DI-Container used by the WhampsChallenge for more details on how it works.

# Classes offered by the library

## Generated types

My goal is to at one point also generate documentation comments, but for now I have to resort to describing the library generated types in this wiki. \
For the generated types, thay are described in a generic way. The actual generated content will be described language-independent in the respective level description within this wiki.

### The `Game` class

The class `Game` which exists for every level is a mainly means to execute actions. Thus it contains a method for each action that is defined in the level. The parameters of the action are the parameters of the method. One example is the `Move`-action defined in every level:

```C# 
    public static TResult Move(Direction direction) ...
    public static async Task<TResult> Move(Direction direction) ...
```

As you can see for every action there are to methods defined in the library, a synchronous and an asynchronous one. Both do the same, but one is a blocking-call that waits for the engine to respond, the other is non-blocking and lets you do other things while the communication with the engine is done.

### The result-type

Each level has a result type (called `TResult` in the previous section) which contains the result of the action you just executed. The type itself is described in the wiki page of the respective level in a language-independent way.

## Non-generated types 

The non-generated types have MSDoc-comments, so your IDE should be able to show meaningful documentation. However here is a short description of each of these types.

- `IAgent` \
  This type describes the interface for an agent. It mainly contains a parameterless `Run`-method that starts the agent logic.
- `IContestEntry` \
  This type describes the interface for an entry to the contest. One entry mainly consists of meta-information (who you are, how you want to name your contestant, etc.) and a mapping of IAgent-implementations to the levels they will run in.

## Helper types added by the shared library

The contestant library depends on a shared library which offers you some helper classes that are used by the engine too. You are free to use these to store your knowledge about the world within your IAgent implementation.

- `IMap<TDirection, TFieldContent>` \
  This generic interface describes a map of the world. You won't have to bother with the type parameters if you use the pre-implemented maps as described later
- `IField<TDirection, TFieldContent>` \
  This generic interface describes a single field in the map of the world. Again the type parameters will be filled automaticall if you use one of the pre-implemented map types.
- `FourDirections.DynamicSizedMap<TFieldContent>` \
  This implementation of `IMap` implements a map of unknown size with fields being connected by the four cardinal directions (North, East, South, West) as they are used in the first levels.\
  By specifying TFieldContent, you can define what data type to store for each field.
- `FourDirections.FixedSizeMap<TFieldContent>` \
  This implementation of `IMap` implements a map of known size with fields being connected by the four cardinal directions. This type is used in the game engine to generate the 5x5-worlds in the first levels.

