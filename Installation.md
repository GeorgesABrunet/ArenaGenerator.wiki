# Installing on Windows

## Installing the precompiled plugin (Blueprint and C++ projects)
You can check the releases for a precompiled version of the plugin for your engine version.

### In your project
You have to extract the plugin in the `Plugins` folder of your project.
For instance: `D:\PathToYourProject\Plugins`

## Installing the sources of the plugin (C++ projects only)

Clone or download the plugin sources into your project's Plugins folder.
Install Visual Studio with the "C++ for Video Games development" modules.
Regenerate your project's .sln (right click on the .uproject and choose Generate Visual Studio project files).
Open the .sln in Visual Studio and build it.

# Installing on MacOS

Build plugin from source (Blueprint and C++ projects)
I do not have a Mac, so you will have to compile the plugin yourself.

Clone or download the plugin sources somewhere (referred later as PluginPath).
Open the .uplugin file in the plugin's folder in a text editor and add Mac to the whitelisted platforms for both listed modules:

`"WhitelistPlatforms": ["Win64", "Mac"]`

Open the terminal and change the working directory to wherever RunUAT.sh is located.
(e.g. /Users/Shared/Epic Games/UE_5.3/Engine/Build/BatchFiles)
You may need to run this command to make sure the script is executable: chmod +x RunUAT.sh
Then, run the following command (replace PluginPath with your plugin location and OutputPath with the location where you want the compiled binaries to be placed):

`./RunUAT.sh BuildPlugin -Plugin="/PluginPath/ProceduralDungeon.uplugin" -Package="/OutputPath" -Rocket -TargetPlatforms=Mac`

Finally copy your OutputPath folder into your engine's or project's Plugins folder.
