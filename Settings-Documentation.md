# Settings Documentation

## GameSettings *( Object )*
Type: Object

- **DisableAutoaim** *( boolean )*
  - When true, the patcher will set all of the game settings that control auto-aim to 0.
  
- **DisableNpcDodge** *( boolean )*
  - When true, the patcher will apply the NPC "Ninja Dodge" fix.

- **MaxAttachedArrows** *( integer )*
  - The maximum number of projectiles that can be stuck into an actor at the same time.
  - Most users should be able to handle very high numbers here, if you want to make some pin-cushions.
  - Minimum value is 0.
  - *Vanilla: 3*

- **FullDrawArrowSpeedMult** *( float )*
  - The speed multiplier applied to arrows shot from a fully drawn bow.
  - *Vanilla: 1*

- **ArrowRecoveryChance** *( integer )*
  - The percentage chance of a projectile being recoverable from an actor's inventory.
  - Minimum value is 0, maximum value is 100.
  - *Vanilla: 33*

## MiscTweaks *( Object )*

- **DisableSupersonic** *( boolean )*
  - When true, the patcher will remove the "Supersonic" flag from all projectiles it modifies. The Supersonic flag removes sound effects from in-flight projectiles, and does not have any influence on NPC detection.

- **DisableGravityBloodcursed** *( boolean )*
  - When true, the patcher will set the gravity value of the Dawnguard DLC's Bloodcursed Elven Arrows to 0. This makes hitting the sun with more punishing physics presets feasible.
  
- **PatchTraps** *( boolean )*
  - When true, the patcher will also modify the physics of trap projectiles such as the dart trap found in nordic ruins, and the ballista trap found in dwemer ruins.

- **FlagAllDisableCombatAutoAim** *( boolean )*
  - This option is experimental! Adds a flag to all projectiles that disables combat auto-aim.


## ProjectileTweaks *( Object Array )*
Each element of this array represents one projectile category.

- **Priority** *( integer )*
   - The priority level for this category. 
   - The highest-priority applicable category is used.

- **MatchList** *( string array )*
   - For a category to be considered applicable for a given record, this list must contain at least one word found in that records Editor ID.
   - Leaving this empty will make this category applicable to all records.

- **Speed** *( float )*
   - This controls the speed of all projectiles in the section.

- **Gravity** *( float )*
   - This controls the gravity of all projectiles in the section.

- **ImpactForce** *( float )*
   - This controls the impact force of all projectiles in the section. Impact Force is the amount of force imparted into whatever objects the arrow collides with.

- **SoundLevel** *( enum )*
   - This controls the amount of noise that all projectiles in this section produce while in-flight. This determines whether an NPC will notice a projectile fly past them, but does not change the amount of noise produced by impacts, or firing loud weapons such as crossbows.
   - Possible values are:
      - Silent
      - Normal
      - Loud
      - VeryLoud


## Blacklist *( FormLink Array )*
Allows blacklisting certain projectiles that the patcher should not modify.


## FunTweaks *( Object )*
  - **Enabled** *( boolean )*
    - When false (unchecked), none of the settings in this section have any effect.

  - **FlagAllHitscan** *( boolean )*
    - When true, adds the *Hitscan* flag to all non-blacklisted projectiles.

  - **FlagAllExplosive** *( boolean )*
    - When true, adds the *Explosive* flag to all non-blacklisted projectiles.

  - **FlagAllPinLimbs** *( boolean )*
    - When true, adds the *Pins Limb* flag to all non-blacklisted projectiles.


## Other

- **verbose-log** *( boolean )*
  - When true, prints additional info to the Synthesis log.
    - Print out the current configuration.
    - Print a message when a record is skipped.
    - Print the total number of modified records.
  - This is highly useful for debugging, and should be enabled whenever you're changing the settings on this page, as it produces a more useful log.
