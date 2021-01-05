## Command Classes

Commands are specified in their own class files inside the module folder. The standard naming scheme for commands are the name of the command, followed by `Command`. For example, the class name for the `~avatar` command will be `AvatarCommand`.

The class must be a partial class, with the same name as the module folder it is in, with the namespace of `Dexter.Commands`.

```cs
// Example of the style of a command class.
namespace Dexter.Commands {
    public partial class UtilityCommands {

    }
}
```

Note: the class should **not** extend DiscordModule. This declaration is reserved for the `_Initialization` class *only*. For more information, check [our module wiki page](https://github.com/Frostrix/Dexter/wiki/Creating-Your-First-Module).

## Command Method

For a command to be valid, it must have a return type of Task or Task<RuntimeResult>. Typically, you might want to mark this method as async, although it is not required.

Then, flag your command with the CommandAttribute. Note that you must specify a name for this command, except for when it is part of a Module Group.

### Command Parameters

Adding parameters to a command is done by adding parameters to the parent Task.

For example:
- To take an integer as an argument from the user, add `int Num`.
- To take a user as an argument from the user, add `IUser User`.
- ...etc.

#### Type Readers

A command can accept nearly any type of argument; the following Types are supported arguments:

- bool
- char
- sbyte/byte
- ushort/short
- uint/int
- ulong/long
- float, double, decimal
- string
- enum
- DateTime/DateTimeOffset/TimeSpan
- Any nullable value-type (e.g. int?, bool?)
- Any implementation of IChannel/IMessage/IUser/IRole

#### Optional Parameters

Parameters, by default, are always required. To make a parameter optional, give it a default value `(i.e., int num = 0)` or use the `[Optional]` attribute.

#### Parameters with Spaces

To accept a space-separated list, set the parameter to params Type[].

Should a parameter include spaces, the parameter must be wrapped in quotes. For example, for a command with a parameter string food, you would execute it with !favoritefood "Key Lime Pie".

If you would like a parameter to parse until the end of a command, flag the parameter with the `[Remainder]` attribute. This will allow a user to invoke a command without wrapping a parameter in quotes.

### Attributes

Dexter employs the use of a variety of attributes to add information of a command, its usage and context of it. The following attributes are available for use in commands.

- `[Command(CommandName...)]` - specifies the name of the command.
- `[Summary(Summary...)]` - specifies a brief summary of the command that will be shown in the `~help` command, unless overriden by the `[ExtendedSummary]` attribute (see bellow).
- `[Alias(Aliases...)]` - specifies other names that the command may come under.
- `[BotChannel]` - specifies the given command can only be run in a dedicated bot channel.
- `[CommandCooldown(Cooldown...)]` - specifies the given command can only be used X seconds in a channel, specified by the COOLDOWN parameter parsed. Overrides if the command is sent in a specified bot channel.
- `[ExtendedSummary(Summary...)]` - specifies an extended summary of a command that will not show in the help menu but rather the command `~help [COMMAND]`.
- `[RequireAdministrator]` - specifies the given command may only be used by an Administrator.
- `[RequireModerator]` - specifies the given command may only be used by a Moderator.
- `[RequireBotPermission(ChannelPermission...)]` - specifies a specific channel permission the command requires to run.

## Command Methods

Modules have access to the following methods. These methods can simply be used through invoking.

- BuildEmbed (EmojiEnum)
    - Takes in the thumbnail of the embed you wish to create.
    - Returns a new embed builder with the specified thumbnail and color assosiated.

- SendForAdminApproval (CallbackMethod, CallbackParameters, Author, Proposal)
    - Takes in the method that the approval will callback to, a dictionary of parameters, the ID of the author and the proposal for the confirmation.
    - Builds a proposal embed (similar to suggestions) that will be sent in the given moderator channel.

- CreateReactionMenu (EmbedBuilders, Channel)
    - Creates a scrollable reaction menu of pages for each embed in the array of embed builders to be sent to a channel.

- CreateEventTimer (CallbackMethod, CallbackParameters, Expiration Time, TimerType)
    - Takes in the method that the timer will run on the set expiration given, as well as the parameters that will be parsed.
    - Returns the ID of the time that has been added to the database.

### Command Context

Every command can access the execution context through the Context property on DiscordModule. ICommandContext allows you to access the message, channel, guild, user, and the underlying Discord client that the command was invoked from.

The properties on this context will be Socket entities.

### Example `~say` Command

```cs
namespace Dexter.Commands {

    public partial class FunCommands {

        [Command("say")]
        [Summary("I do have a voice! Use the ~say command to speak *through* me!")]
        [Alias("speak")]
        [RequireBotPermission(ChannelPermission.ManageMessages)]
        [RequireModerator]

        public async Task SayCommand([Remainder] string Message) {
            await Context.Message.DeleteAsync();
            await Context.Channel.SendMessageAsync(Message);
        }

    }

}
```

### Warning

Avoid using long-running code in your modules wherever possible. Long-running code, by default, within a command module can cause gateway thread to be blocked; therefore, interrupting the bot's connection to Discord.

If you wish to use long running code, you may specify your command to run asynchronously. This is not recommended for commands that use databases.

To run the command asynchronously, you may specify the `RunMode` of the command to be `RunMode.Async`.

This can be set in the Command attribute.
`[Command("cmdexample", RunMode = RunMode.Async)]
`

## Extended Reading

For more information on how to create complex commands, we recommend you check out the official Discord.Net documentation as this will go through all the methods and classes that you can interface with. 