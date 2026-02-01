## Fab versions table

The table below shows which plugin version is uploaded to Fab.com for each Engine version.

Also, read the next section below for more info on each version.

Engine Version | Fab.com Version
-------------- | -------------------
UE 5.7         | v2.4 🆕
UE 5.6         | v2.4 🆕
UE 5.5         | v2.4 🆕
UE 5.4         | v2.4 🆕
UE 5.3         | v2.4 🆕
UE 5.2         | v2.4 🆕
UE 5.1         | v2.4 🆕
UE 5.0         | v2.4 🆕
UE 4.27        | v2.4 🆕
UE 4.26        | v1.4
UE 4.25        | v1.4
Older          | ---

## Plugin versions and features

In the following table, you can see the plugin versions supported on each engine version, and the features supported on each.

Engine<br>Version  | Plugin<br>Version | BP  | AnimBP | Anim<br>Graph | State<br>Machine       | BT  | EQS | Project-Wide<br>cleaning
--------------- | -------------- |---- | ------ | --------- | ------------------ | --- | ---| ---
UE 5.5-5.7      | v2.4 🆕       | ✅ | ✅     | ✅        | ✅<sub>1</sub>    | ✅ | ✅ | ✅
UE 5.3-5.4      | v2.4 🆕       | ✅ | ✅     | ✅        | ✅<sub>1</sub>    | ✅ | ⚠️<sub>1</sub> | ✅
UE 4.27-5.2     | v2.4 🆕       | ✅ | ✅     | ✅        | ✅<sub>1</sub>    | ⚠️<sub>2</sub> | ⚠️<sub>1</sub> | ✅
UE 4.25-4.26    | v1.5           | ✅ | ✅     | ❌        | ❌                | ❌  | ❌ | ❌
UE 4.24 or less | ---            | ❌ | ❌     | ❌        | ❌                | ❌  | ❌ | ❌

* ⚠️<sub>1</sub> -> EQS cleaning is unavailable using the toolbar buttons due to an Engine bug that prevents them from being displayed ([PR-11958](https://github.com/EpicGames/UnrealEngine/pull/11958)). You can still use the keyboard shortcut (Ctrl+Shift+C by default).
* ⚠️<sub>2</sub> -> Behavior Tree is unavailable using the toolbar buttons due to an Engine bug that prevents them from being displayed ([PR-10345](https://github.com/EpicGames/UnrealEngine/pull/10345)). You can still use the keyboard shortcut (Ctrl+Shift+C by default).
* ✅<sub>1</sub> -> The "Hide Unused" button is displayed in the State Machine editor, but it currently doesn't work due to the State Machine nodes not supporting that feature.
