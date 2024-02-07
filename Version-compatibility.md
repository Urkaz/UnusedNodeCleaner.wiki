## Marketplace versions table

This table shows each Engine version's plugin version uploaded to the Marketplace. Read below for more info on each version.

Engine Version | Marketplace Version | Last Known Supported Version
-------------- | ------------------- | ----------------------
UE 5.4         | ?                   | ?
UE 5.3         | v2.1                | v2.1
UE 5.2         | v2.1                | v2.1
UE 5.1         | v2.1                | v2.1
UE 5.0         | v2.0                | v2.1
UE 4.27        | v1.5                | v2.1
UE 4.26        | v1.4                | v1.5
UE 4.25        | ---                 | v1.5
Older          | ---                 | ---

## Plugin versions and notes

Newer plugin versions may work with older engine versions (like v2.1 in UE 5.0), but some new functionality may be unavailable. See the notes below:

### v2.0-v2.1
This version introduced the cleaning of Animation Graphs, State Machines, Behavior Trees, and EQS.
Engine Version  | Notes
--------------- | -----------------------------------------
UE 5.4          | EQS cleaning is unavailable using the toolbar due to an Engine bug ([PR-10628](https://github.com/EpicGames/UnrealEngine/pull/10628)).
UE 5.3          | EQS cleaning is unavailable using the toolbar due to an Engine bug ([PR-10628](https://github.com/EpicGames/UnrealEngine/pull/10628)).
UE 5.0-5.2      | Behavior Tree and EQS cleaning is unavailable using the toolbar due to an Engine bug ([PR-10345](https://github.com/EpicGames/UnrealEngine/pull/10345) & [PR-10628](https://github.com/EpicGames/UnrealEngine/pull/10628)).
UE 4.27 or less | Uncharted territory, but it should work with the same limitations as 5.0.

### v1.5
This version only supported the most basic Blueprint Graphs.
Engine Version  | Notes
--------------- | -----------------------------------------
UE 4.25-5.3     | ---
UE 4.26         | The Marketplace has v1.4, but v1.5 can be obtained using a different Engine version. Read the section below.
UE 4.25         | Not available on the Marketplace, v1.5 can be obtained using a different Engine version. Read the section below.
UE 4.24 or less | Uncharted territory.

## Downloading and using the plugin in an old Engine version

The Unreal Marketplace only allows uploading Code Plugins for the last three engine versions. This makes old versions of the engine outdated with old versions of the plugin on the Marketplace. With a few tricks you can download use the last supported plugin version in an old engine version.

### Downloading v2.1
* Install UE 5.1-5.3 on your computer using the Epic Games Launcher. I recommend unchecking all components ("Starting Content", "Source Code", etc) except the "Basic Components (Required)" for a lightweight and faster download.
* Install the plugin in the downloaded engine using the Epic Games Launcher.
* Go to the engine installation folder and navigate to "Engine > Plugins > Marketplace". The "UnusedNodeCleaner" plugin should be there.
* Copy the plugin folder from the previous step and paste it into the same directory of your desired engine version.
* Edit the "UnusedNodeCleaner.uplugin" file and delete the "EngineVersion" line.

### Downloading v1.5
* Install UE 4.27 on your computer using the Epic Games Launcher. I recommend unchecking all components ("Starting Content", "Source Code", etc) except the "Basic Components (Required)" for a lightweight and faster download.
* Install the plugin in the downloaded engine using the Epic Games Launcher.
* Go to the engine installation folder and navigate to "Engine > Plugins > Marketplace". The "UnusedNodeCleaner" plugin should be there.
* Copy the plugin folder from the previous step and paste it into the same directory of your desired engine version.
* Edit the "UnusedNodeCleaner.uplugin" file and delete the "EngineVersion" line.

