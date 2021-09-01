## Projectile Categories
This is a list of stat groups that are applied to similarly-named projectiles, as determined by the ***MatchList***.  
Each element of this array represents one projectile category, with their own separate values.

- **Identifier**  - *string*  
    A name that identifies this category to the user.  
    This is not used by the patcher, but is included in logs to help you determine which category was chosen for a projectile.  

- **Priority**  - *integer*  
    The priority level for this category.  
    The highest-priority applicable category is used.  

- **Speed**  - *float*  
    This controls the speed of all projectiles in the section.  

- **Gravity**  - *float*  
    This controls the gravity of all projectiles in the section.  

- **ImpactForce**  - *float*  
    This controls the impact force of projectiles in this section.  
    Impact Force is the amount of force imparted into whatever objects or actors the arrow collides with.

- **SoundLevel**  - *enum*  
    This controls the amount of detectable noise that all projectiles in this section produce while in-flight.  
    Determines whether an NPC will notice a projectile fly past them.  
    Does not modify the noise created by impacts, or the noise of firing loud weapons such as crossbows.  
    - Silent
    - Normal
    - Loud
    - VeryLoud  

- **Flags**  - *object list*  
    This list is the exact same type as the **Global Flag Tweaks** list, but flags specified here always take priority.  
  - **Flag**  - *enum*  
      This is the projectile flag to add/remove from records in this section.
  - **State**  - *enum*  
      This determines whether the flag should be added or removed from records in this section.

- **MatchList**  - *string list*  
    Also known as **common names**, this is a list of words that appear in the **Editor ID** of projectile records.  
    As long as at least one word in this list appears in a projectiles editor ID, this category is considered applicable,  
    with one exception; ***Leaving this empty will make this category applicable to ALL records.***  
  
    The vanilla game *generally* uses this naming scheme: ***"`Quest/DLC` `Type` `Material` Projectile"***, ex. `ArrowIronProjectile`, `MQ101ArrowSteelProjectile`  
    However, there are outliers to this format, and any projectiles added by mods may or may not follow this naming scheme.  


## Global Flag Tweaks
This is a list of projectile flags that are applied to *all* projectiles modified by the patcher.  

- **Flags**  - *object list*  
    This is a list of projectile flags, and whether to add or remove them.
    *This list is applied globally.*
    You can also specify flags on a per-projectile basis through the ***Projectile Categories*** section.
  - **Flag**  - *enum*  
      This is the projectile flag to add/remove from all records.
  - **State**  - *enum*  
      This determines whether the flag should be added or removed from all records.

## Game Settings  
These are settings that modify archery-related game settings.  

- **Disable Auto-Aim**  - *boolean*  
    When checked / true, sets all auto-aim-related Game Settings to 0.  

- **Fix Ninja-Dodge**  - *boolean*  
    When checked / true, sets the fCombatDodgeChance for NPCs to 0.  
    This may conflict with non-script-based dodge mods.  

- **Max Attached Arrows**  - *integer*  
    This changes the maximum number of arrows/bolts that can be shot into the same actor before the previous projectiles start disappearing.  
    Does not impact performance unless you're trying to make pin cushions.  
    Vanilla defaults to 3, the patcher defaults to 8.  

- **Fully Drawn Speed Mult**  - *float*  
    Speed multiplier applied to arrows shot from a fully drawn bow.  
    Defaults to 1.0  

- **Recovery Chance**  - *integer*  
    The percentage chance that an arrow/bolt will appear in an actors inventory after shooting them.  
    Defaults to 33  


## Blacklist  
Allows blacklisting certain projectiles that the patcher should not modify.  
These can be added interactively through the GUI by searching for the **Editor ID** of a projectile.  
In the `settings.json` file, entries are stored in the format: "`Form ID`:`Plugin Filename`"  
***Note that synthesis does not include the mod index of Form IDs**; The first 2 digits that correspond to load order.*  