# Introduction

### The first step to creating commands is to create a module.

A module is an organizational pattern that allows you to write your commands in different classes and have them automatically loaded.

Discord.Net's implementation of "modules" means that the lifetime of a module instance is only as long as the command is being invoked.

## Module Folders

Dexter handles command modules differently from the standard Discord.NET implementation. Each category of commands, i.e. a command module, has its own folder. These folders follow the following naming specification:

- The type of commands that exist in the module, i.e. `Utility`, followed by `Commands`. Therefore, the `Utility` module will be all the commands in the `UtilityCommands` folder.

Each class file in this folder is a *partial class*. These partial classes together make up the module's class on compile.

These partial classes also belong to the `Dexter.Commands` namespace rather than the `Dexter.Commands.MODULE` namespace, as once they are compiled they will all be able to be located in the same place.

## Initializing A Module

As modules need to be initialized so the compiler knows both what dependencies to inject into the class and for the CommandService to understand that this class is a module, each module *must* have its own initialization class where these attributes can be found.

This class is called `_Initialization.cs`, and should be found in each module's folder.

To specify this class is a module, *only* the `_Initialization` file should extend upon the abstract `DiscordModule` class. Classes extending this abstract class are what are to be loaded up into our CommandService.

This class should be a `public partial class`, like all other classes in the folder.

The following is an example of the UtilityCommands' `_Initialization.cs` class.

```cs
namespace Dexter.Commands {

    public partial class UtilityCommands : DiscordModule {

        public LoggingService LoggingService { get; set; }

        public ProfileService ProfileService { get; set; }

        public DiscordSocketClient DiscordSocketClient { get; set; }

    }

}
```

### Notes:

- This class extends the `DiscordModule` class, specifying that it is a module.

- This class is in the `Dexter.Commands` namespace, as all other command classes in this module should be.

- This class is a `public partial` class, as to be able to be loaded up properly with all the other partial classes containing our commands.

- Each injected dependency *must* be public with the { get; set; } attributes.

## Attributes

Modules can currently only take in one attribute, that being the `EssentialModule`. This attribute specifies that the given module *cannot be disabled* as it is vital to the function of Dexter. Currently, only two modules have this flag.

- The HelpCommands module, which is used to find helpful information on the commands currently in the CommandService.

- The ConfigurationCommands module, which is used to both enable and disable modules that cause issues or the likes.

Module attributes *have to be specified* in the `_Initialization.cs` class.

## Module Methods

Modules have access to the following methods. These methods can simply be used through invoking.

- BuildEmbed (EmojiEnum)
    - Takes in the thumbnail of the embed you wish to create.
    - Returns a new embed builder with the specified thumbnail and color assosiated.

- SendForAdminApproval (CallbackMethod, CallbackParameters, Author, Proposal)
    - Takes in the method that the approval will callback to, a dictionary of parameters, the ID of the author and the proposal for the confirmation.
    - Builds a proposal embed (similar to suggestions) that will be sent in the given moderator channel.

- CreateReactionMenu (EmbedBuilders, Channel)
    - Creates a scrollable reaction menu of pages for each embed in the array of embed builders to be sent to a channel.

- CreateEventTimer (CallbackMethod, CallbackParameters, ExpirationTime)
    - Takes in the method that the timer will run on the set expiration given, as well as the parameters that will be parsed.