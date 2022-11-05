# All Preset Variables
### Script Functions (Added By Default)
- `function new()` Called when script is created.
- `function destroy()` Called when script is destroyed.
- `function update(elapsed:Float)` A function that is called every frame.
- `function trace(_)` This function will trace any objects you put in it, `trace("hi", "t") //prints hi,t`
- `function import(path:String, ?as:Null<String>)` Will import as the haxe function would work (EXCULDES ABSTRACTS LIKE FLXCOLOR).
### Haxe Classes (Added By Default)
- `Std` A shortcut to the [Std Class](https://api.haxe.org/Std.html).
- `Type` A shortcut to the [Type Class](https://api.haxe.org/Type.html).
- `Reflect` A shortcut to the [Reflect Class](https://api.haxe.org/Reflect.html).
- `Math` A shortcut to the [Math Class](https://api.haxe.org/Math.html).
- `StringTools` A shortcut to the [StringTools Class](https://api.haxe.org/StringTools.html).
- `FileSystem` A shortcut to the [FileSystem Class](https://api.haxe.org/sys/FileSystem.html). **[THIS IS ONLY ACCESSIBLE ON THE SYS PACKAGE]**
- `File` A shortcut to the [File Class](https://api.haxe.org/sys/io/File.html). **[THIS IS ONLY ACCESSIBLE ON THE SYS PACKAGE]**
- `Sys` A shortcut to the [Sys Class](https://api.haxe.org/Sys.html). **[THIS IS ONLY ACCESSIBLE ON THE SYS PACKAGE]**
### HaxeFlixel and OpenFL: Classes, Variables, and Functions (Added By Default)
#### Classes
- `Lib` A shortcut to the [Lib Class](https://api.openfl.org/openfl/Lib.html).
- `Capabilities` A shortcut to the [Capabilities Class](https://api.openfl.org/openfl/system/Capabilities.html).
- `ShaderFitler` A shortcut to the [ShaderFitler Class](https://api.openfl.org/openfl/filters/ShaderFilter.html).
- `FlxG` A shortcut to the [FlxG Class](https://api.haxeflixel.com/flixel/FlxG.html).
- `FlxBasic` A shortcut to the [FlxBasic Class](https://api.haxeflixel.com/flixel/FlxBasic.html).
- `FlxObject` A shortcut to the [FlxObject Class](https://api.haxeflixel.com/flixel/FlxObject.html).
- `FlxSprite` A shortcut to the [FlxSprite Class](https://api.haxeflixel.com/flixel/FlxSprite.html).
- `FlxGraphic` A shortcut to the [FlxGraphic Class](https://api.haxeflixel.com/flixel/graphics/FlxGraphic.html).
- `FlxTween` A shortcut to the [FlxTween Class](https://api.haxeflixel.com/flixel/tweens/FlxTween.html).
- `FlxEase` A shortcut to the [FlxEase Class](https://api.haxeflixel.com/flixel/tweens/FlxEase.html).
- `FlxTimer` A shortcut to the [Class](https://api.haxeflixel.com/flixel/util/FlxTimer.html).
- `FlxText` A shortcut to the [FlxText Class](https://api.haxeflixel.com/flixel/text/FlxText.html).
- `FlxTextFormat` A shortcut to the [FlxTextFormat Class](https://api.haxeflixel.com/flixel/text/FlxTextFormat.html).
- `FlxTextFormatMarkerPair` A shortcut to the [FlxTextFormatMarkerPair Class](https://api.haxeflixel.com/flixel/text/FlxTextFormatMarkerPair.html).
- `FlxTextBorderStyle` A shortcut to the [FlxTextBorderStyle Class](https://api.haxeflixel.com/flixel/text/FlxTextBorderStyle.html).
- `FlxShader` A shortcut to the [Class](https://api.haxeflixel.com/flixel/system/FlxShader.html).
- `FlxRuntimeShader` A shortcut to the [FlxRuntimeShader Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/shaders/FlxRunTimeShader.hx).
- `FlxSound` A shortcut to the [FlxSound Class](https://api.haxeflixel.com/flixel/system/FlxSound.html).
#### Variables
-  `var state:FlxState` A shortcut to [FlxG.state](https://api.haxeflixel.com/flixel/FlxG.html#state).
- `var camera:FlxCamera` A shortcut to the [FlxG.camera](https://api.haxeflixel.com/flixel/FlxG.html#camera).
#### Functions 
-  `function add(obj:FlxBasic)` A shortcut to [FlxG.state.add(obj)](https://api.haxeflixel.com/flixel/FlxG.html#state).
- `function insert(postion:Int, obj:FlxBasic)` A shortcut to [FlxG.state.insert(postion, obj)](https://api.haxeflixel.com/flixel/FlxG.html#state).
- `function remove(obj:FlxBasic)` A shortcut to [FlxG.state.remove(obj)](https://api.haxeflixel.com/flixel/FlxG.html#state).
- `function colorFromRGB(Red:Int, Green:Int, Blue:Int, Alpha:Int = 255)` A shortcut to [FlxColor.fromRGB(Red, Green, Blue, Alpha)](https://api.haxeflixel.com/flixel/util/FlxColor.html#fromRGB).
- `function colorFromString(str:String)` A shortcut to [FlxColor.fromString(str)](https://api.haxeflixel.com/flixel/util/FlxColor.html#fromString).
### Game/PlayState: Classes, Variables, and Functions (Added When in PlayState)
#### Classes
- `PlayState` A shortcut to [PlayState's Current Instance](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/states/game/PlayState.hx#L255).
#### Variables
- `var curStep:Int` A shortcut to PlayStates's curStep.
- `var curBeat:Int` A shortcut to PlayStates's curBeat.
- `var bpm:Float` A shortcut to PlayStates's bpm.
- `var camGame:FlxCamera` A shortcut to PlayStates's camGame.
- `var camHUD:FlxCamera` A shortcut to PlayStates's camHUD.
- `var camOther:FlxCamera` A shortcut to PlayStates's camOther.
- `var camFollow:FlxPoint` A shortcut to PlayStates's camFollow.
- `var :` A shortcut to PlayStates's .
- `var :` A shortcut to PlayStates's .
- `var :` A shortcut to PlayStates's .
- `var :` A shortcut to PlayStates's .
- `var :` A shortcut to PlayStates's .
- `var :` A shortcut to PlayStates's .
- `var :` A shortcut to PlayStates's .
#### Functions

 