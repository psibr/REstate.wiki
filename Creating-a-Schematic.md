REstate provides a `SchematicBuilder` that helps guide you through creating a schematic from scratch.

To begin we call the create schematic method.
```csharp
var schematic = REstateHost.Agent
    .CreateSchematic<string, string>("LoggerMachine")
```

The type parameters on the method correlate to state and input types to be used in the schematic, as seen in the definition: `CreateSchematic<TState, TInput>`. The only parameter is the name of the schematic.

Next we need to define our initial state, the state the machine will be in when it is created.
```csharp
    .WithState("Created", state => state
        .AsInitialState())
```
The state value is the string `"Created"`, state values should be unique.

The second parameter is a lambda that allows you to modify the definition of the state generated. Here we use the `.AsInitialState()` method.

Next we can define another state, but this time with an action, a transition from the `"Created"` state, and a special type of transition called a re-entrance, which is to say there is a transition from the state into itself, like a loop or recursion.

First, we define the state `"Ready"` and start the state modifier lambda like before.
```csharp
    .WithState("Ready", state => state
```

Then, we can define a transition from our first state '"Created"' into our new state `"Ready"` when the machine receives the input `"log"`.
```csharp
        .WithTransitionFrom("Created", "log")
```

Then, we can allow the re-entrant transition, '"Ready" -> "Ready"' when the machine receives the input `"log"`.
```csharp
        .WithReentrance("log")
```

Now that we have the acceptable transitions defined, we can add an action that should execute when the state is transitioned into. 

The first parameter is known as the `ConnectorKey`, it is just a `string` that corresponds to a connector (and it's associated configuration) that has been registered with REstate. REstate ships with a `LogEntryConnector` that has several configurations available: `"log info"`, `"log debug"`, `"log trace"`, `"log warn"`, `"log error"`, `"log critical"`, where the second word is the logging level to use. For this example we use the `"log info"` connector key since our log message provides some "business value". 

The second parameter is a lambda that lets us further define the `OnEntry` action just like previously on state.

```csharp
        .WithOnEntry("log info", onEntry => onEntry
```

An OnEntry action can be given a description to make it less cryptic.
```csharp
            .DescribedAs("Logs the payload as a message.")
```

Going further, we can add some settings to our connector. The settings the connector will use vary per connector, so refer to their documentation for what is available and how to use them, but we can take a look at the `log` connector now.

The `log` connector has just one possible setting: `messageFormat`. When provided it lets you specify the format of the message that will be logged. There are a number of allowed special tokens such as `{schematicName}` that will be replaced at run-time with the current machine's values. 

```csharp
            .WithSetting(
                key: "messageFormat", 
                value: "{schematicName}({machineId}) entered {state} on {input}. Message: {payload}")))
```
_Note: To keep on-topic we won't discuss payloads here, but in another topic._

Finally to wrap it up, we can call the `.Build()` method to convert the `SchematicBuilder<TState, TInput>` to the serializer-friendly `Schematic<TState, TInput>`.

```csharp
    .Build();
```

The final code would look like this:
```csharp
var schematic = REstateHost.Agent
    .CreateSchematic<string, string>("LoggerMachine")

    .WithState("Created", state => state
        .AsInitialState())

    .WithState("Ready", state => state
        .WithTransitionFrom("Created", "log")
        .WithReentrance("log")
        .WithOnEntry("log info", onEntry => onEntry
            .DescribedAs("Logs the payload as a message.")
            .WithSetting(
                key: "messageFormat", 
                value: "{schematicName}({machineId}) entered {state} on {input}. Message: {payload}")))

    .Build();
```