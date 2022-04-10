# Frequently Asked Questions

## How to enable the plugin

Open Unreal Engine, click on `Edit > Plugins` and search for "Unused Node Cleaner". Check the `Enabled` checkbox and restart the engine.

## How can I make Unused Node Cleaner to be applied on every project?

Find the plugin installation folder (it should be something like `C:\Program Files\Epic Games\UE_4.27\Engine\Plugins\Marketplace\UnusedNodeCleaner`.

Open the `UnusedNodeCleaner.uplugin` file with your prefered text editor and add `"EnabledByDefault": true,` below the line `"Installed": true,`.

## Why can't I use the "Hide unrelated" Unreal feature while using the "Hide unused" feature from the plugin?

The plugin uses the same engine functionality to fade out the unused nodes as for the "Hide unused" feature as the "Hide unrelated". For this reason, having both enabled at the same time is not possible as that may cause some problems visualizing the nodes.

We will investigate if there is another way to do the same without interfering with the "Hide unrelated" Unreal feature.

## I have the plugin enabled but the buttons are not there?

The "Material Editor" and the "Behaviour Tree Editor" are currently not supported. If you find any other editor that doesn't have the plugin buttons, please open a new [Bug Report](https://github.com/Urkaz/UnusedNodeCleaner/issues/new?assignees=Urkaz&labels=bug%2C+pending&template=bug_report.md&title=).

## The compilation of the plugin fail...

Please open a new [Bug Report](https://github.com/Urkaz/UnusedNodeCleaner/issues/new?assignees=Urkaz&labels=bug%2C+pending&template=bug_report.md&title=) with all the details.

## How can I help you with the plugin?

If you want to give some feedback or request a new feature, open a new [Feature request](https://github.com/Urkaz/UnusedNodeCleaner/issues/new?assignees=&labels=feature%2C+pending&template=feature_request.md&title=) with all the details.
Also, recommend the plugin if you like it and write a review in the Unreal Marketplace :)