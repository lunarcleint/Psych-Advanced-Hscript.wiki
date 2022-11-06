## What is a Script?

A script is a file with [hscript](https://github.com/HaxeFoundation/hscript) code inside it, it must have one of these file extensions `["hx", "hscript", "hsc", "hxs"]`.

#### It is important to know that these [Haxe](https://haxe.org/) syntaxes are not supported in hscript:
- [package](https://haxe.org/manual/type-system-modules-and-paths.html)
- [import](https://haxe.org/manual/type-system-import.html) (there is another function that emulates the purpose of this function)
- [classes](https://haxe.org/manual/types-class-instance.html)
- [typedefs](https://haxe.org/manual/type-system-typedef.html)
- [metadata](https://haxe.org/manual/lf-metadata.html)
## Default packages and Functions 
#### Script Functions (Added By Default)
- `var name:String` This will either be the file name, or "stage" if its a stage.
- `function new()` Called when script is created.
- `function destroy()` Called when script is destroyed.
- `function update(elapsed:Float)` A function that is called every frame.
- `function trace(_)` This function will trace any objects you put in it, `trace("hi", "t") //prints hi,t`
- `function import(path:String, ?as:Null<String>)` Will import as the haxe function would work, this only imports classes. It is important to treat the haxe classes you import carefully since they maybe be turned into another type depending on the platform.
- `function addScript(scriptName:String):Dynamic` This will add any script in `scripts/`, this functions also returns `getScript(scriptName)`
- `function getScript(scriptName:String):Dynamic` This will give the script's local functions and variables as a [Dynamic](https://haxe.org/manual/types-dynamic.html) object.
- `ScriptReturn` a shortcut to the enum [ScriptReturn](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/script/Script.hx#L17-L21)
 
See more on Preset Variables: [Script API 1: All Preset Variables](https://github.com/lunarcleint/Psych-Advanced-Hscript/wiki/Script-API-1:-All-Preset-Variables)

## Running a Script
There are 4 types of scripts you can run:
- Song Scripts: These are any scripts in the folder of the current song you are playing (it will run all of them even if inside another folder)
- Stage Scripts: These are scripts in the `/stages` folder with the exact same name as the stage's json, will have the script name "stage"
- Character Scripts: These scripts run whenever any character is created in [PlayState](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/states/game/PlayState.hx#L286), same file name as json
- Global Scripts: These are any scripts inside the folder `scripts/global` and any folders in there too