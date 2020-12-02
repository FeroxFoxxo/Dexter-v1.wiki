## Dependencies

Make sure you have the following dependencies available:

* Windows

* Visual Studio Community **Preview**

    * .NET Desktop Development checked in the Workloads tab.

    * .NET 5.0 Runtime, Github Extension and Git For Windows checked in the Individual Components tab.

## Cloning the repository

To clone the Dexter repository, please click *Clone a Repository* inside Visual Studio in the Welcome screen, setting the repository to be a GitHub repository with the URL of `https://github.com/Frostrix/Dexter`. Click "Open" and it should clone the repository.

## Updating Discord.Net

By default, Dexter runs the NIGHTLY version of Discord.NET rather than one on NUGET to support new API changes to Discord. To set Discord.NET to pull from nightly, follow the instructions bellow.

1. Go to Tools -> NuGet Package Manager -> Package Manager Settings.

2. Click on `Package Sources` and add a new package source called `Discord.Net` with the repository of `https://www.myget.org/F/discord-net/api/v3/index.json` by clicking the green plus sign at the top. Click OK.

3. Go to Tools -> NuGet Package Manager -> Manage NuGet packages for solution.

4. Go to the `Updates` tab and select `Include prerelease`.

5. Click on the checkbox next to Discord.NET (if available) and click the `Install` button next to the prerelease version you wish to update to if you already are not on the current version of Discord.NET.

## Setting up configurations

Open up the solution file (Dexter.SLN) and find the JSONExemplars.ZIP file. This file outlines example configuration files that you can use with Dexter for testing purposes.

1. Double click the JSONExemplars.ZIP compressed folder.

2. Extract the .JSON files in the contents of JSONExemplars to your Desktop.

3. Drag these .JSON files into the Configurations folder inside the Dexter solution in Visual Studio.

4. Check all these .JSON files are set to `Copy if newer` in the `Copy to Output Directory` option in the `Properties` window.

5. Edit the configurations in the JSON files to the suitable configurations for your setup. Most notably setting the `TOKEN` string in the BotConfiguration.JSON folder to be the token of your bot.

## Starting Dexter

To initialize Dexter, please click the `Start` button at the top of the Visual Studio toolbar. This will build the program and launch it.

Once it has initialized, it will print `Gateway: Ready` and the ASCII art at the top should change to the name of the bot. The title of the console should also change accordingly, showing related information.

To enable notifications for when Dexter has booted, please enable the `EnableStartupAlert` field in the `BotConfiguration.JSON` file. This will post into the channel specified in `ModerationLogChannelID`.