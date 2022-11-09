# All Preset Variables
### Script Functions (Added By Default)
- `function new()` Called when script is created.
- `function destroy()` Called when script is destroyed.
- `function update(elapsed:Float)` A function that is called every frame.
- `function trace(_)` This function will trace any objects you put in it, `trace("hi", "t") //prints hi,t`
- `function import(path:String, ?as:Null<String>)` Will import as the haxe function would work, this only imports classes. It is important to treat the haxe classes you import carefully since they maybe be turned into another type depending on the platform.
- `function addScript(scriptName:String):Dynamic` This will add any script in `scripts/`, this functions also returns `getScript(scriptName)`
- `function getScript(scriptName:String):Dynamic` This will give the script's local functions and variables as a [Dynamic](https://haxe.org/manual/types-dynamic.html) object.
- `ScriptReturn` a shortcut to the enum [ScriptReturn](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/script/Script.hx#L17-L21)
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
### FNF's Classes
- `ClientPrefs` A shortcut to the [ClientPrefs Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/data/ClientPrefs.hx).
- `WeekData` A shortcut to the [WeekData Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/data/WeekData.hx).
- `Highscore` A shortcut to the [Highscore Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/data/Highscore.hx).
- `StageData` A shortcut to the [StageData Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/data/StageData.hx).
- `Paths` A shortcut to the [Paths Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/data/Paths.hx).
- `Song` A shortcut to the [Song Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/song/Song.hx).
- `Section` A shortcut to the [Section Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/song/Section.hx).
- `Conductor` A shortcut to the [Conductor Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/song/Conductor.hx).
- `Note` A shortcut to the [Note Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/objects/Note.hx).
- `StrumNote` A shortcut to the [StrumNote Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/objects/StrumNote.hx).
- `NoteSplash` A shortcut to the [NoteSplash Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/objects/NoteSplash.hx).
- `Character` A shortcut to the [Character Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/objects/Character.hx).
- `Boyfriend` A shortcut to the [Boyfriend Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/objects/Boyfriend.hx).
### Game/PlayState: Classes, Variables, and Functions (Added When in PlayState)
#### Classes
- `PlayState` A shortcut to the [PlayState Class](https://github.com/lunarcleint/Psych-Advanced-Hscript/blob/master/source/states/game/PlayState.hx). Please note that this is not the current instance of Playstate, for that use `PlayState.instance`.
#### Variables
- `var curStep:Int` A shortcut to PlayStates's curStep.
- `var curBeat:Int` A shortcut to PlayStates's curBeat.
- `var bpm:Float` A shortcut to PlayStates's bpm.
- `var camGame:FlxCamera` A shortcut to PlayStates's camGame.
- `var camHUD:FlxCamera` A shortcut to PlayStates's camHUD.
- `var camOther:FlxCamera` A shortcut to PlayStates's camOther.
- `var camFollow:FlxPoint` A shortcut to PlayStates's camFollow.
- `var camFollowPos:FlxObject` A shortcut to PlayStates's camFollowPos.
- `var boyfriend:Boyfriend` A shortcut to PlayStates's boyfriend.
- `var dad:Character` A shortcut to PlayStates's dad.
- `var gf:Character` A shortcut to PlayStates's gf.
- `var boyfriendGroup:FlxSpriteGroup` A shortcut to PlayStates's boyfriendGroup.
- `var dadGroup:FlxSpriteGroup` A shortcut to PlayStates's dadGroup.
- `var gfGroup:FlxSpriteGroup` A shortcut to PlayStates's gfGroup.
- `var notes:FlxTypedGroup<Note>` A shortcut to PlayStates's notes.
- `var strumLineNotes:FlxTypedGroup<StrumNote>` A shortcut to PlayStates's strumLineNotes.
- `var playerStrums:FlxTypedGroup<StrumNote>` A shortcut to PlayStates's playerStrums.
- `var opponentStrums:FlxTypedGroup<StrumNote>` A shortcut to PlayStates's opponentStrums.
- `var unspawnNotes:Array<Note>` A shortcut to PlayStates's unspawnNotes.
#### Functions
- `function startCountdown()` Called when PlayState's startCountdown is called, you can use `return ScriptReturn.PAUSE` to stop the function.
- `function create()` Called when the end of PlayState's create (createPost).
- `function countdownTick(tick:Int)` Called when a count down tick happens.
- `function updateScore(missed:Bool)` Called when PlayState's updateScore is called.
- `function songStart()` Called when PlayState's startSong is called.
- `function eventEarlyTrigger()` Called when PlayState's eventEarlyTrigger is called, return the amount of time (miliseconds) you want a event to be early by.
- `function resume()` Called when PlayState resumes the game.
- `function pause()` Called when PlayState pauses the game, you can use `return ScriptReturn.PAUSE` to stop the function.
- `function spawnNote(note:Note)` Called when PlayState creates a note.
- `function updatePost(elapsed:Float)` Called at the end of PlayState's update.
- `function gameOver()` Called when PlayState sends player to game over, you can use `return ScriptReturn.PAUSE` to stop the function.
- `function event(name:String, val1:Dynamic, val2:Dynamic)` Called when PlayState's triggerEventNote is called.
- `function endSong()` Called when PlayState's endSong is called, you can use `return ScriptReturn.PAUSE` to stop the function.
- `function ghostTap(key:Int)` Called when PlayState's detects a ghostTap.
- `function noteMiss(note:Note)` Called when PlayState's noteMiss is called.
- `function noteMissPress(dir:Int)` Called when PlayState's noteMissPress is called.
- `function opponentNoteHit(note:Note)` Called when PlayState's opponentNoteHit is called.
- `function goodNoteHit(note:Note)` Called when PlayState's goodNoteHit is called.
- `function stepHit(step:Int)` Called when PlayState's stepHit is called.
- `function beatHit(beat:Int)` Called when PlayState's beatHit is called.
- `function recalculateRating()` Called when PlayState's  is called, you can use `return ScriptReturn.PAUSE` to stop the function.
- **OVERRIDE** `function add(obj:FlxBasic, ?front:Bool = false)` Adds a object behind the characters, use front to add on top.

 