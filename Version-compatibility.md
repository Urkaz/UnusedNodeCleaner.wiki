The Unreal Marketplace only allows uploading Code Plugins for the last three engine versions. This makes old versions of the engine left with old versions on the Marketplace, but with a few tricks, you can use the last supported version in an old version.

Engine Version | Marketplace Version | Last Supported Version | Notes
-------------- | ------------------- | ---------------------- | -----
UE 5.3         | v2.0                | v2.0                   | 
UE 5.2         | v1.5                | v1.5                   | 
UE 5.1         | v1.5                | v1.5                   | 
UE 5.0         | v1.5                | v1.5                   | 
UE 4.27        | v1.5                | v1.5                   | 
UE 4.26        | v1.4                | v1.5                   | The Marketplace has v1.4, but v1.5 can be obtained by downloading the plugin using a different Engine version (like 4.27) and removing the "EngineVersion" line in the .uplugin file.
UE 4.25        | ---                 | v1.5                   | The plugin can't be uploaded from the Marketplace, but v1.5 can be obtained by downloading it using a different Engine version (like 4.27) and removing the "EngineVersion" line in the .uplugin file.
Older          | ---                 | ---                    | This is uncharted territory. v1.5 may work with older versions but who knows?


Newer versions of the plugin may work with older engine versions (like v2.0 prior to UE 5.3), but new some functionality introduced in v2.0 may be missing due to engine limitations.