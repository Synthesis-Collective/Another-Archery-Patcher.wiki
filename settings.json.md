## This is the default `settings.json` file:

```json
{
  "ProjectileTweaks": [
    {
      "Identifier": "Default",
      "Speed": 5000.0,
      "Gravity": 0.34,
      "ImpactForce": 0.44,
      "SoundLevel": "Silent",
      "Priority": 0,
      "MatchList": []
    },
    {
      "Identifier": "Arrows",
      "Speed": 5000.0,
      "Gravity": 0.34,
      "ImpactForce": 0.44,
      "SoundLevel": "Silent",
      "Priority": 1,
      "MatchList": [
        "Arrow"
      ]
    },
    {
      "Identifier": "Bolts",
      "Speed": 5900.0,
      "Gravity": 0.34,
      "ImpactForce": 0.64,
      "SoundLevel": "Normal",
      "Priority": 1,
      "MatchList": [
        "Bolt"
      ]
    },
    {
      "Identifier": "Explosive Bolts",
      "Speed": 5900.0,
      "Gravity": 0.34,
      "ImpactForce": 2.0,
      "SoundLevel": "Loud",
      "Priority": 1,
      "MatchList": [
        "Bolt"
      ]
    },
    {
      "Identifier": "Spears",
      "Speed": 2800.0,
      "Gravity": 0.13,
      "ImpactForce": 1.1,
      "SoundLevel": "Silent",
      "Priority": 1,
      "MatchList": [
        "Riekling",
        "SSM",
        "Throw"
      ]
    },
    {
      "Identifier": "Dart Traps",
      "Speed": 2000.0,
      "Gravity": 0.07,
      "ImpactForce": 0.2,
      "SoundLevel": "Normal",
      "Priority": 2,
      "MatchList": [
        "TrapDart"
      ]
    },
    {
      "Identifier": "Ballista Traps",
      "Speed": 6200.0,
      "Gravity": 0.69,
      "ImpactForce": 75.0,
      "SoundLevel": "VeryLoud",
      "Priority": 3,
      "MatchList": [
        "TrapDweBallista"
      ]
    },
    {
      "Identifier": "Bloodcursed Arrows",
      "Speed": 5000.0,
      "Gravity": 0.0,
      "ImpactForce": 0.44,
      "SoundLevel": "Silent",
      "Priority": 2,
      "MatchList": [
        "DCL1ArrowElvenBloodProjectile",
        "DLC1AurielsBloodDippedProjectile"
      ]
    }
  ],
  "GameSettings": {
    "DisableAutoaim": true,
    "DisableNpcDodge": true,
    "MaxAttachedArrows": 3,
    "FullDrawArrowSpeedMult": 1,
    "ArrowRecoveryChance": 33
  },
  "MiscTweaks": {
    "DisableSupersonic": true,
    "DisableGravityBloodcursed": true,
    "PatchTraps": true,
    "FlagAllDisableCombatAutoAim": false
  },
  "Blacklist": [
    "105EE6:Skyrim.esm"
  ],
  "FunTweaks": {
    "Enabled": false,
    "FlagAllHitscan": false,
    "FlagAllExplosive": false,
    "FlagAllPinLimbs": false
  }
}
```