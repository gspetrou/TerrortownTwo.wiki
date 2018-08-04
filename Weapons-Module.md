# About this module
This module handles functions, hooks, and convars related to weapons, their spawning, import scripts, and other general weapon data. It also has to do with overriding or "redirecting" certain entities so that they spawn another entity. This is done to for example convert all weapon_zm_revolver entities to weapon_ttt_deagle entities. More on this is explained in the Entity Redirects section below.

## Entity Redirects
The entity and weapon redirect system handles the replacement certain map entities by other entities. You can see currently redirected entities in [sh_entity_redirects.lua](https://github.com/gspetrou/TerrortownTwo/blob/master/terrortwo/gamemode/library/weapons/sh_entity_redirects.lua), specifically with the `TTT.Weapons.RedirectedEntities` and `TTT.Weapons.RedirectedWeapons` tables. You can add a new redirect by following the same form as the other entities/weapons. Below is a simple template:

```Lua
TTT.Weapons.RedirectedWeapons["myWeaponClass"] = {
	Base = "weaponClassToInheritFrom",
	AnyOtherKey = "anyOtherValue"
}
TTT.Weapons.RedirectedEntities["myEntityClass"] = {
	Base = "entityClassToInheritFrom",
	AnyOtherKey = "anyOtherValue"
}
```

You can see that you can also add any other variables to the weapon/entity class. For example: `print(weapons.Get("myEntityClass").AnyOtherKey)` would output "anyOtherValue". All original TTT weapons and entities are given the IsOriginalTTTEntity variable set to true. Every single redirected entity is given the IsConvertedEntity variable set to true.

## Enumerations

**Weapon Kinds:**
- WEAPON_INVALID = 0
- WEAPON_UNARMED = 1
- WEAPON_MELEE = 2
- WEAPON_CARRY = 3
- WEAPON_PRIMARY = 4
- WEAPON_SECONDARY = 5
- WEAPON_GRENADE = 6
- WEAPON_EQUIP1 = 7
- WEAPON_EQUIP2 = 8
- WEAPON_SPECIALEQUIP = 9

Each weapon must be given a Kind set to one of these enums in order to determine what slot the weapon takes up.

**Crowbar Door Open Types:**
- OPEN_NO = 0
- OPEN_ROT = 1
- OPEN_DOOR = 2
- OPEN_BUT = 3
- OPEN_NOTOGGLE = 4

These enumerations are used to determine an entity's openability by the crowbar. OPEN_NO means the crowbar cannot open the entity.

## Ammo Types

I simplified all ammo names down to the below list. You can see their definitions in [sh_weapons.lua](https://github.com/gspetrou/TerrortownTwo/blob/master/terrortwo/gamemode/library/weapons/sh_weapons.lua).

 - ar
 - pistol_heavy
 - pistol_light
 - sniper
 - shotgun_buckshot
 - none
