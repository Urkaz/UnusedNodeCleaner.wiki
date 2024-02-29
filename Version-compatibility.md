## Marketplace versions table

The Unreal Marketplace only allows uploading Code Plugins for the last three engine versions. Currently, those versions are UE **5.3**, **5.2**, and **5.1**. That makes it impossible to update the plugin on the Marketplace for UE 5.0 or older even if the last plugin version is compatible.

The table below shows which plugin version is uploaded to the Marketplace for each Engine version, and in the "last known supported version" column you can see the last working version verified in each engine version. At the end of this section, you can find how to download the "last known supported version" if the Marketplace version is outdated.

Also, read the next section below for more info on each version.

Engine Version | Marketplace Version | Last Known Supported Version
-------------- | ------------------- | ----------------------
UE 5.4         | ---                 | v2.3 🆕
UE 5.3         | v2.3 🆕            | v2.3 🆕
UE 5.2         | v2.3 🆕            | v2.3 🆕
UE 5.1         | v2.3 🆕            | v2.3 🆕
UE 5.0         | v2.0                | v2.3 🆕
UE 4.27        | v1.5                | v2.3 🆕
UE 4.26        | v1.4                | v1.5
UE 4.25        | ---                 | v1.5
Older          | ---                 | ---

## Plugin versions and features

In the following table, you can see the plugin versions supported on each engine version, and the features supported on each.

Engine<br>Version  | Plugin<br>Version | BP  | AnimBP | Anim<br>Graph | State<br>Machine       | BT  | EQS | Project-Wide<br>cleaning
--------------- | -------------- |---- | ------ | --------- | ------------------ | --- | ---| ---
UE 5.3-5.4      | v2.3 🆕       | ✅ | ✅     | ✅        | ✅<sub>1</sub>    | ✅ | ⚠️<sub>1</sub> | ✅
UE 4.27-5.2     | v2.3 🆕       | ✅ | ✅     | ✅        | ✅<sub>1</sub>    | ⚠️<sub>2</sub> | ⚠️<sub>1</sub> | ✅
UE 4.25-4.26    | v1.5           | ✅ | ✅     | ❌        | ❌                | ❌  | ❌ | ❌
UE 4.24 or less | ---            | ❌ | ❌     | ❌        | ❌                | ❌  | ❌ | ❌

* ⚠️<sub>1</sub> -> EQS cleaning is unavailable using the toolbar buttons due to an Engine bug that prevents them from being displayed ([PR-10628](https://github.com/EpicGames/UnrealEngine/pull/10628)). You can still use the keyboard shortcut (Ctrl+Shift+C by default).
* ⚠️<sub>2</sub> -> Behavior Tree is unavailable using the toolbar buttons due to an Engine bug that prevents them from being displayed ([PR-10345](https://github.com/EpicGames/UnrealEngine/pull/10345)). You can still use the keyboard shortcut (Ctrl+Shift+C by default).
* ✅<sub>1</sub> -> The "Hide Unused" button is displayed in the State Machine editor, but it currently doesn't work due to the State Machine nodes not supporting that feature.

## Downloading and using the plugin for an old Engine version

As mentioned earlier, the Unreal Marketplace only allows uploading Code Plugins for the last three engine versions, making it impossible to update it on earlier versions. You can download the "last known supported version" for your desired Unreal Engine version with a few tricks:

1. Go to the first table of this page and find your desired engine version. Take note of the "Last Known Supported Version" for your desired engine version.
2. In the same table, in the "Marketplace Version" column, find the newest engine version that has the same version as the one you noted in the previous step. You will need this for the next step.
   1. (For example, let's say you are using UE 5.0. The "Last Known Supported Version" for UE 5.0 is v2.3. We take a look at the table again and find that UE 5.4 is the newest engine version that has the v2.2 plugin version in the Marketplace).
3. Open the Epic Games Launcher and install the Unreal Engine version from step 2. I recommend unchecking all components ("Starting Content", "Source Code", "Debug Symbols", etc) except the "Basic Components (Required)" for a lightweight and fast download.
   1. (Following the same example as before. We install UE 5.4).
4. Install the plugin in the engine installed in step 3.
5. Go to the engine installation folder and navigate to "Engine > Plugins > Marketplace". The "UnusedNodeCleaner" plugin folder should be there.
6. Copy the plugin folder from the previous step and paste it into the same directory of your desired engine version.
7. (Optional) Edit the "UnusedNodeCleaner.uplugin" file and delete the line containing "EngineVersion".
8. Now you can uninstall the engine downloaded in step 3 as you won't need it anymore.
