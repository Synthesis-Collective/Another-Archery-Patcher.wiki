# Settings Reference
&nbsp;&nbsp;&nbsp;&nbsp;These are the settings available through the Synthesis GUI or the JSON file located at:  
&nbsp;&nbsp;&nbsp;&nbsp;*\<Synthesis Installation Directory\>*`/Data/Another-Archery-Patcher/settings.json`  
&nbsp;&nbsp;&nbsp;&nbsp;If you don't know how JSON files work, or are confused about variable types, see the **Variable Type Reference** at the bottom of this page.  


## Projectile Categories  
*Type: array*  
*of type: object*   
&nbsp;&nbsp;&nbsp;&nbsp;This is a list of stat groups that are applied to similarly-named projectiles, as determined by the ***MatchList***.  
&nbsp;&nbsp;&nbsp;&nbsp;Each element of this array represents one projectile category, with their own separate values.  

- **Identifier**  
  *Type: string*  
    A name that identifies this category to the user.  
    This is not used by the patcher, but is included in logs to help you determine which category was chosen for a projectile.  

- **Priority**  
  *Type: integer*  
    The priority level for this category.  
    The highest-priority applicable category is used.  

- **Speed**  
  *Type: float*  
    This controls the speed of all projectiles in the section.  

- **Gravity**  
  *Type: float*  
    This controls the gravity of all projectiles in the section.  

- **ImpactForce**  
  *Type: float*  
    This controls the impact force of projectiles in this section.  
    Impact Force is the amount of force imparted into whatever objects or actors the arrow collides with.

- **SoundLevel**  
  *Type: enum*  
    This controls the amount of detectable noise that all projectiles in this section produce while in-flight, which determines whether an NPC will notice a projectile fly past them.  
    Does not modify the noise created by impacts, or the noise of firing loud weapons such as crossbows.  
    Possible values for ***SoundLevel*** are:
    - Silent
    - Normal
    - Loud
    - VeryLoud  

- **Flags**  
  *Type: array*  
  *of type: object*  
    This list is the exact same type as the **Global Flag Tweaks** list, but flags specified here always take priority.  
  - **Flag**  
  *Type: enum*  
      This is the projectile flag to add/remove from records in this section.  
      Possible values for ***Flag*** are:
      - Hitscan
      - Explosion
      - AltTrigger
      - MuzzleFlash
      - CanBeDisabled
      - CanBePickedUp
      - Supersonic
      - PinsLimbs
      - PassThroughSmallTransparent
      - DisableCombatAimCorrection
      - Rotation
  - **State**  
  *Type: enum*  
      This determines whether the flag should be added or removed from records in this section.  
      Possible values for ***State*** are:
      - Add
      - Remove
      

- **MatchList**  
  *Type: array*  
  *of type: string*  
    Also known as **common names**, this is a list of words that appear in the **Editor ID** of projectile records.  
    As long as at least one word in this list appears in a projectiles editor ID, this category is considered applicable,  
    with one exception; ***Leaving this empty will make this category applicable to ALL records.***  
  
    The vanilla game *generally* uses this naming scheme: `<Quest/DLC><Type><Material>Projectile`, ex. `ArrowIronProjectile`, `MQ101ArrowSteelProjectile`  
    However, there are outliers to this format, and any projectiles added by mods may or may not follow this naming scheme.  


## Global Flag Tweaks
  *Type: array*  
  *of type: object*  
&nbsp;&nbsp;&nbsp;&nbsp;This is a list of projectile flags that are applied to *all* projectiles modified by the patcher.  
&nbsp;&nbsp;&nbsp;&nbsp;***This list is applied to all projectiles, but can be overridden on a per-category basis. See Projectile Categories -> Flags***  
&nbsp;&nbsp;&nbsp;&nbsp;To remove a flag entry in the settings menu, click the background of an entry to select it, then click the `x` icon at the top.

  - **Flag**  
  *Type: enum*  
      This is the projectile flag to add/remove from all records.  
      Possible values for ***Flag*** are:
      - Hitscan
      - Explosion
      - AltTrigger
      - MuzzleFlash
      - CanBeDisabled
      - CanBePickedUp
      - Supersonic
      - PinsLimbs
      - PassThroughSmallTransparent
      - DisableCombatAimCorrection
      - Rotation
  - **State**  
  *Type: enum*  
      This determines whether the flag should be added or removed from all records.  
      Possible values for ***State*** are:
      - Add
      - Remove

## Game Settings  
Type: *object*  
&nbsp;&nbsp;&nbsp;&nbsp;These are settings that modify archery-related game settings.  

- **Disable Auto-Aim**  
  *Type: boolean*  
    When checked / true, sets all auto-aim-related Game Settings to 0.  

- **Fix Ninja-Dodge**  
  *Type: boolean*  
    When checked / true, sets the fCombatDodgeChance for NPCs to 0.  
    This may conflict with non-script-based dodge mods.  

- **Max Attached Arrows**  
  *Type: integer*  
    This changes the maximum number of arrows/bolts that can be shot into the same actor before the previous projectiles start disappearing.  
    Does not impact performance unless you're trying to make pin cushions.  
    Vanilla defaults to 3, the patcher defaults to 8.  

- **Fully Drawn Speed Mult**  
  *Type: float*  
    Speed multiplier applied to arrows shot from a fully drawn bow.  
    Defaults to 1.0  

- **Recovery Chance**  
  *Type: integer*  
    The percentage chance that an arrow/bolt will appear in an actors inventory after shooting them.  
    Defaults to 33  


## Blacklist  
  *Type: array*  
  *of type: FormLink*  
&nbsp;&nbsp;&nbsp;&nbsp;Allows blacklisting certain projectiles that the patcher should not modify.  
&nbsp;&nbsp;&nbsp;&nbsp;These can be added interactively through the GUI by searching for the **Editor ID** of a projectile.  
&nbsp;&nbsp;&nbsp;&nbsp;In the `settings.json` file, entries must follow this format: "`Form ID`:`Plugin Name`", ex. `"105EE6:Skyrim.esm"`  
&nbsp;&nbsp;&nbsp;&nbsp;***Note that synthesis does not include the mod index of Form IDs**; The first 2 digits that correspond to load order.*  



# Variable Type Reference
&nbsp;&nbsp;&nbsp;&nbsp;This is a list of the variable types present in the `settings.json` file in **layman's terms**.  
&nbsp;&nbsp;&nbsp;&nbsp;***Note: When editing the `settings.json` file directly, be mindful of commas!***  
&nbsp;&nbsp;&nbsp;&nbsp;***All elements except for the last one before the closing bracket must have a comma suffix!***

- integer  
  A positive or negative number that *cannot* contain decimal values.  
  Ex: `-2`, `-1`, `0`, `1`, `2`  

- float  
  A positive or negative number that contains decimal values.  
  Ex: `-2.0`, `-0.5`, `0.0`, `0.5`, `2.0`

- boolean  
  A boolean is a very simple variable type that can only have one of two values.  
  You can think of them as a single bit value in binary, either a 1 (true) or a 0 (false). (Despite them using a byte of memory)  
  Ex: `true`, `false`

- string  
  A sequential list of characters internally stored in an array, also known as ***string of characters***, or ***words***.  
  Strings must be enclosed by quotation marks.  
  Can contain any valid unicode character.  
  Ex: `"Hello World!"`  
  *Note: Due to enums and strings appearing very similar, check the settings reference before changing these values.*

- enum  
  An enum, or enumerator, can only have a pre-defined set of possible values, each represented by a word.  
  You can think of it like a drop-down menu with preset options.  
  Enum values are case-sensitive, must be surrounded by quotes, and cannot contain spaces.  
  Ex: `"Silent"`, `"Normal"`, `"Loud"`, `"VeryLoud"`  
  *Note: Due to enums and strings appearing very similar, check the settings reference before changing these values.*

- object  
  A container for other variables.  
  Synthesis uses objects to represent sections in the settings menu.  
  Objects ***must contain all variables in a section, even if those variables are empty.***  
  Most of the arrays used in the settings file contain objects.  
  Objects must be enclosed by brackets, ex: `{ ... }`

- array  
  An array is a list of values of arbitrary length.  
  An array can only hold one *variable type*.
  You can add or remove elements freely, but be mindful of commas!  
  Arrays must be enclosed by square brackets, ex: `[ ... ]`
