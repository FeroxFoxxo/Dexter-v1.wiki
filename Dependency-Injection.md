# Introduction

Dexter is bundled with a very barebone Dependency Injection service. It is recommended that you use DI when writing your modules.

In the constructor of your module, any parameters will be filled in by the IServiceProvider that you've passed.

Any publicly settable properties will also be filled in the same manner.

## The Initialize Dependencies class

The InitializeDependencies class is the entrance of the program. It is where dependencies are injected into all of their respected classes and where the bot starts up.

The following classes can be injected, as are loaded up through reflexion.

- An instance of the `DiscordSocketClient` and `CommandService`.
- All classes extending `JSONConfiguration`, loaded up from data using their respective JSON files.
- All database classes, i.e. classes extending `EntityDatabase`, with data objects from their SQLite databases.
- All modules extending `DiscordModule`, used to callback to classes as modules invoked by commands are only initialized per command run.
- All services extending `InitializableModule`.

### Example of dependency injection

```cs
// After setting up dependency injection, modules will need to request
// the dependencies to let the library know to pass 
// them along during execution.

// Dependency can be injected in two ways with Dexter.
// You may inject any required dependencies via...
// the module constructor
// -or-
// public settable properties

// Injection via constructor
public partial class DatabaseCommands : DiscordModule {

    private readonly DatabaseService _database;

    public DatabaseModule(DatabaseService database) {
        _database = database;
    }

}

// Injection via public settable properties
public partial class DatabaseCommands : DiscordModule {

    public DatabaseService DbService { get; set; }

}
```

### Dexter Dependencies

The conventional scheme for Dexter is to inject the properties through public getters and setters. This makes the code easier to read.