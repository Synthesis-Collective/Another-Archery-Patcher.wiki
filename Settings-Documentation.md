# Settings Documentation

## GameSettings

- **DisableAutoaim** *( boolean )*
  - When true, the patcher will set all of the game settings that control auto-aim to 0.
  
- **DisableNpcDodge** *( boolean )*
  - When true, the patcher will apply the NPC "Ninja Dodge" fix.


## MiscTweaks

- **DisableSupersonic** *( boolean )*
  - When true, the patcher will remove the "Supersonic" flag from all projectiles it modifies. The Supersonic flag removes sound effects from in-flight projectiles, and does not have any influence on NPC detection.

- **DisableGravityBloodcursed** *( boolean )*
  - When true, the patcher will set the gravity value of the Dawnguard DLC's Bloodcursed Elven Arrows to 0. This makes hitting the sun with more punishing physics presets feasible.
  
- **PatchTraps** *( boolean )*
  - When true, the patcher will also modify the physics of trap projectiles such as the dart trap found in nordic ruins, and the ballista trap found in dwemer ruins.
  - As of version 1.2 these values are not able to be modified by the user, however I can easily add this feature if someone requests it.
    *( I didn't want to clutter the settings menu any more than it already is )*


## ArrowTweaks, BoltTweaks, & ThrowableTweaks
- **enabled** *( boolean )*
  - When true, the settings in the corresponding section will be applied to projectiles that match that section's matchlist.
     
- ### **Stats**

  - **Speed** *( float )*
     - This controls the speed of all projectiles in the section.

  - **Gravity** *( float )*
     - This controls the gravity of all projectiles in the section.

  - **ImpactForce** *( float )*
     - This controls the impact force of all projectiles in the section. Impact Force is the amount of force imparted into whatever objects the arrow collides with.

  - **SoundLevel** *( enum - ( "Silent", "Normal", "Loud", "VeryLoud" ) )*
     - This controls the amount of noise that all projectiles in this section produce while in-flight. This determines whether an NPC will notice a projectile fly past them, but does not change the amount of noise produced by impacts, or firing loud weapons such as crossbows.

- **matchlist** *( string array )*
  - The list of common names used to identify projectiles of this type. Bethesda decided to mark all physical projectiles as having the type "Arrow", and as such this list is needed for the patcher to differentiate between Arrows, Bolts, and other projectile types such as throwable spears & bombs.
  - Please note that removing default entries from a projectile type's matchlist will likely break that section.
  - **Be very careful when changing values here!**


## Blacklist

- **enabled** *( boolean )*
  - When true, does not allow any changes to projectiles that appear in the blacklist. Disabling this disables the blacklist.

- **Record** *( FormLink array )*
  - This setting is intended for users of the Synthesis Settings UI, and I don't recommend changing anything here through the JSON file.

- **matchlist** *( string array )*
  - This setting allows you to specify any number of Editor IDs and/or Form IDs that should not be modified by the patcher.
  - Entries are **case insensitive**.
  - Allows both Form IDs and Editor IDs.


## Other

- **verbose-log** *( boolean )*
  - When true, prints additional info to the Synthesis log.
    - Print out the current configuration.
    - Print a message when a record is skipped.
    - Print the total number of modified records.
  - This is highly useful for debugging, and should be enabled whenever you're changing the settings on this page, as it produces a more useful log.
