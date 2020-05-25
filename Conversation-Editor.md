# General Tips
Prefer giving commands their own line unless they print text in a message.

Use the game's conversations as a guide. When in doubt, copy what the game does.

# FAQ
**I found a Japanese emotion or portrait, but I don't want to copy the kana every time I use it. What can I do?**

Paragon stores emotion and portrait translations in files that you can easily modify. For emotions, add an entry to "Modules/ServiceData/FE14EmotionTranslations.json". For portraits, add an entry to "Modules/ServiceData/FE14PortraitOverrides.json".

**My changes did not show up in game. Did I do something wrong?**
The conversation editor does not automatically save changes as you type. Press "Save" or "Preview" to save your changes to a specific conversation. Note that this *only* saves the active conversation.

**I'm getting weird overlapping text in game. How can I fix this?**
Try using a `$Emotions` command before the message. This will give the game a chance to refresh the textbox.

# Command Reference
## $HasPermanents
**Example**: `$HasPermanents`

**Effect**: Allow for the player's name or arguments to be used in a conversation. This typically goes at the top of the script before anything else.

## $ConversationTypeCommand
**Example**: `$ConversationType 1`

**Effect**: Change the display type used for the conversation. 0 is typically used for battle conversations. 1 is for conversations with full busts like supports and most cutscenes.

## $NewSpeaker
**Example**: `$NewSpeaker Hinoka`

**Effect**: Add a new speaker to the conversation. After this command, you should use the `$Reposition` command to place them in the scene. The speaker name is determined by the name value in the "Portraits / FaceData" module. If you need to use different portraits with the same name, add a portrait override to "Modules/ServiceData/FE14PortraitOverrides.json".

## $Reposition
**Example**: `$Reposition 3`

**Effect**: Sets the active speaker's position in the scene. For conversation type 1, 3 positions a speaker to the left. 7 positions a speaker to the right.

## $SetSpeaker
**Example**: `$SetSpeaker Ryoma`

**Effect**: Change the active speaker. This determines whose portrait is highlighted and who shows up on the name plate for the next message.

## $Emotions
**Example**: `$Emotions(Standard,Blush,Sweat)`

**Effect**: Apply all emotions between the parentheses to the active speaker. Emotions are translated from Japanese. If a translation does not exist, Paragon will display the untranslated text. If you want to change an emotion's translation or add new translations, modify "Modules/ServiceData/FE14EmotionTranslations.json".

## $PlayVoice
**Example**: `$PlayVoice VOICE_SOLEIL_EVT_S_00`

**Effect**: Play the given voice line.

## $PlaySoundEffect
**Example**: `$PlaySoundEffect SE_EVT_DAMAGE2`

**Effect**: Play the given sound effect.

## $PlayMusic
**Example**: `$PlayMusic(STRM_MAP_A4,1000)`

**Effect**: Play the given music after the given number of milliseconds.

## $StopMusic
**Example**: `$StopMusic 10000`

**Effect**: Stop any playing after after the given number of milliseconds.

## $Alias
**Example**: `$Alias MPID_MyCustomName`

**Effect**: Give the active speaker a different display name.

## $G
**Example**: `$G(Lord,Lady)`

**Effect**: Show different text in the textbox depending on the avatar's gender.

## $Nu
**Example**: `$Nu`

**Effect**: Show the avatar's name in the textbox.

## $Await
**Example**: `$Await`

**Effect**: Wait for a button press before continuing.

## $AwaitAndClear
**Example**: `$AwaitAndClear`

**Effect**: Wait for a button press. Once one is received, clear the textbox. This is equivalent to `$k\n` in the game's script.

## $Clear
**Example**: `$Clear`

**Effect**: Clear the textbox. This is equivalent to `$p` in the game script.

## $DeleteSpeaker
**Example**: `$DeleteSpeaker`

**Effect**: Remove the active speaker from the scene.

## $Panicked
**Example**: `$Panicked`

**Effect**: Change the textbox graphic to a panicked variant.

## $Scrolling
**Example**: `$Scrolling`

**Effect**: Change the animation for textbox changes.

## $CutsceneAction
**Example**: `$CutsceneAction 注目("プレイヤー","エリーゼ");`

**Effect**: Run the given CMB action. Used to trigger actions in 3D cutscenes while a textbox is active.

## $Wait
**Example**: `$Wait 10000`

**Effect**: Wait the given number of milliseconds before proceeding.

## Volume
**Example**: `$Volume(30, 2000)`

**Effect**: Change the music volume to the given number after the given number of milliseconds.

## Dramatic
**Example**: `$Dramatic 100`

**Effect**: Still being researched. Appears to stop the music and play a dramatic noise at the given volume.

## $OverridePortrait
**Example**: `$OverridePortrait 隠`

**Effect**: Replace the active speaker's portraits with something else.

## $ShowMarriageScene
**Example**: `$ShowMarriageScene ニシキ`

**Effect**: Play the given Live2D scene. Used for the marriage scene in avatar S supports.

## $Ramp
**Example**: `$Ramp(STRM_MAP_A4, 10000)`

**Effect**: Play the given music starting at a low volume. Increase the volume to full over the given number of milliseconds.

## $StopRamp
**Example**: `$StopRamp(STRM_MAP_A4, 1000)`

**Effect**: Stop a running ramp for the given music after the given number of milliseconds.

## $SetRampVolume
**Example**: `$SetRampVolume(STRM_MAP_A4, 100, 1000)`

**Effect**: Change the running ramp for the given music to a new volume after the given number of milliseconds.

## $FadeWhite
**Example**: `$FadeWhite 2000`

**Effect**: Fade to white over the given number of milliseconds.

## $FadeOut
**Example**: `$FadeOut 2000`

**Effect**: Fade to black over the given number of milliseconds.

## $FadeIn
**Example**: `$FadeIn 2000`

**Effect**: Fade in over the given number of milliseconds.

## $arg
**Example**: `$arg(0)`

**Effect**: Show the value of the given argument in the textbox. Used to print numbers and text from CMB scripts.