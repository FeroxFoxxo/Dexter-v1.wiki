# Introduction

Dexter's JSON configuration files are used if you need read-only storage that is easy to access and manually update, and are configurations that are constant (that is, they do not change) or are server specific. Bellow outlines the method in which you create a configuration file. These configuration files are loaded up through C#'s in-build System.JSON namespace, in which these are serialized into objects. Keep in mind these objects are **read-only**, i.e: you can not modify and save the configuration files from within Dexter himself.

### Scripting the JSON configuration

The simplest way of storing data is through using a JSON configuration. These JSON configuration C# and .JSON files should both be located in the `Configurations` folder of the bot.

To create a JSON configuration, please create a new C# class file in the `Configurations` folder with the name of the category of configuration, followed by `Configuration`. For example: configurations relating to proposals, including suggestion channels and emoji ID, should have the class name of `ProposalConfiguration`.

This class should be a standard, public class that extends upon `JSONConfig`. The class name should remain the same as the file name and the namespace should still be `Dexter.Configurations`.

Dexter loads in all configurations directly from JSON files and, as such, to simply create a new JSON field you simply write a variable in the C# with the same name and type you wish the configuration to have. This variable **must have** public setters and getters, otherwise the configuration will not load up. For example: if we wish to create a `ulong` of the `ModerationChannelID` we should have a variable of a `public ulong ModerationChannelID { get; set; }`.

### For example, please consider the following `ProfileConfiguration.cs` file:

```cs
using Dexter.Abstractions;
using System.Collections.Generic;

namespace Dexter.Configurations {

    public class ProfilingConfiguration : JSONConfig {

        public string PFPDirectory { get; set; }

        public List<string> PFPExtensions { get; set; }

        public int SecTillProfiling { get; set; }

        public ulong DatabaseBackupChannel { get; set; }

    }

}
``` 

Take note that:

- The class extends the abstract class of `JSONConfig`, used to reflexively identify and load in the class.
- Variables having public getters and setters ( `{ get; set; }` ).

### Setting up the JSON file

On your first run of your program, Dexter will automatically create a blank configuration file based on your variables created in your class. You should drag this file out of your `build` folder, usually found in the `bin/Debug` folder of your project, into the same Configuration folder in your project that your .CS file is located.

From here, you can set the correct configurations that this file should have, making sure that the types match what you have specified in the scripted file.

After you've finished writing your JSON file, you will need to set it to build to the `build` directory with your application. You will be able to do this inside Visual Studio by clicking on the JSON file and setting the `Copy To Output Directory` option in the `Properties` menu to `Copy If Newer`.

If you wish to add a new configuration into your JSON, simply add the new variable in your CS file and add the new configuration to your JSON file with the same variable name as what you have put in your CS file.