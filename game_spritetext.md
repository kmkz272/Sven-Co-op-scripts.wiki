- Author: kmkz (e-mail: al_basualdo@hotmail.com )
- This entity creates a message using sprite files. 

### Files needed

- scripts/maps/kmkz/extra_languages.as
- scripts/maps/kmkz/game_spritetext.as
- scripts/maps/kmkz/game_spritetext_button.as
- scripts/maps/kmkz/string_escape_sequences.as
- sprites/gst/spritefont1.spr
- sprites/gst/spritefont2.spr (optional)

### Keys

``target``
- "Copypointer" Entity to follow. By default with the "!self" value this will stay at its own origin. 

``dmg``
- "Copypointer mode refresh rate" Refreshment rate of the position, in seconds. Useful when this is following another entity. Avoid setting low values or you will get low fps. 

``message``
- "Message Text" Nessage that will be displayed. 

``holdtime``
- "text hold time" Time in seconds that the message will be shown.  

``scale`` 
- "scale" With the scale value you can make the text look bigger or smaller

``model``
- "sprite file to use" Sprite font that will be used to display the message.

``netname``
- "extra sprite file to use"Extra sprites that will be added the complement the message. It is better to not use this for now.

``frags`` 
- "character distance" Distance between letters. 16 by default.

``offset``
- "origin offset" Offset distance from the original position of the entity. 

``angleoffset``
- Rotation offset from the one of the entity. 

``health`` 
-"extra mode" By default is 0. As said above is better to avoid the other values. Do noes not work well.
- 0 : "none"
- 1 : "talk bubble"
- 2 : "anger bubble"
- 3 : "think bubble"
- 4 : "mute bubble"

``armorvalue`` "interaction mode" This sets the way you interact with the text.
- 0 : "just text" this is the default one and shows normal text with no interation.
- 1 : "text with options" this one show the message text and adds options below that when the player uses them they target another entity.
- 2 : "trigger button" this will trigger a target entity when used in the center.

-----
When "text with options" interaction mode is used you can set the targets of the options displayed
with optiontarget 1 to 4. "trigger button mode" only uses optiontarget1. The text of the options
is set by optionmessage 1 to 4 for "text with options" and optionmessage1 for "trigger button mode"
You can move the option button position with optionpositionoffset. This Expects a X,Y vector 11,13 
is an example value this will move 11 units in the X Axis and 13 units in the Y axis. The units are
measured in the letter position. 

``optiontarget1`` 
- "Option1 target"

``optiontarget2`` 
- "Option2 target" 

``optiontarget3`` 
- "Option3 target" 

``optiontarget4`` 
- "Option4 target"

... (Up to 16)

``optionmessage1`` 
- "Option1 text"

``optionmessage2`` 
- "Option2 text"

``optionmessage3`` 
- "Option3 text"

``optionmessage4`` 
- "Option4 text"

... (Up to 16)

``optionpositionoffset1`` 
- "Option1 text"

``optionpositionoffset2`` 
- "Option2 text"

``optionpositionoffset3`` 
- "Option3 text"

``optionpositionoffset4`` 
- "Option4 text"

... (Up to 16)

``noise``
- Entity to fire when holdtime ends.

``weapons``
-"text alingment: by default the text will be aligned to the center of the entity origin, you can change the alignment with the following values:
- 0 : "center"
- 1 : "top left"
- 2 : "bottom left"
- 3 : "top right"
- 4 : "bottom right"

--------------------------------------
Escape sequences available in keys:
I wanted to use the backwards slash but it leaded to problems D:
- /n: break a line. 
- /t: using /t(entity name)/(key)/ you can add an entity keyvalue into the text. Supports !activator and !caller.

Examples:
"there are /tsomegame_counter/frags/ enemies left" will check the frags keyvalue of an entity with "somegame_counter" name add this value like if frags = 5 then "there are 5 enemies left"
"hi /t!activator/netname/, how are you?" will check the netname keyvalue of the activator. If a user with name "kmkz" triggers it then the text will be: "hi kmkz, how are you?"