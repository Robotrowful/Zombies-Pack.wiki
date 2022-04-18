
## Sound
* `Interact_Raygun`
* `Shot_Raygun`
* `Interact_Raygun2`
* `Shot_Raygun2`
* `Interact_Blundergat`
* `Shot_Blundergat`
* `Interact_Thundergun`
* `Shot_Thundergun`
* `Shot_PAP`
* `Shot_Wintershowl`

Sounds have been taken from Black ops 1 (Shot_PAP), The mods: [TFA : CoD Zombies Wonder Weapon SWEPs](https://steamcommunity.com/workshop/filedetails/?id=1420540808) & [Thunder Gun SWEP (Sandbox)
](https://steamcommunity.com/sharedfiles/filedetails/?id=292923863)

## ThingCategory
* `WonderWeapons`
>Label: Wonder Weapons<br>parent: WeaponsRanged
* `PAPWeapons`
>Label: Pack A Punch<br>parent: WeaponsRanged
* `PAPWonderWeapons`
>Label: Wonder Weapons<br>parent: PAPWeapons
* `PerkaColas`
>Label: Perk Colas<br>parent: Drugs

## Research 
* `PackAPunch`
* `WonderWorks`
* `AmmoMatic`
* `PerkACola`

## Thing
All weapons used by the mod use one of these five as a parentname=

* `BaseWonderWeaponGun`
> Uses Thingcategory WonderWeapons <br> Has WonderWorks as researchPrerequisite <br> Has Wond-R-Works as crafting station <br> Default crafting skills is 6 <br> Uses BaseHumanMakeableGun as Parent
* `BaseAmmoMaticGun`
> Has AmmoMatic as researchPrerequisite <br> Has Amm-O-Matic as crafting station <br> Default crafting skill is 7 <br> Uses BaseHumanMakeableGun as Parent
* `BasePackAPunchGun`
> Uses Thingcategory PAPWeapons <br> Has PackAPunch as researchPrerequisite <br> Has Pack-A-Punch as crafting station <br> 5000 Silver crafting cost <br> Uses BaseHumanMakeableGun as Parent
* `BaseWonderAmmoMaticGun`
> Uses Thingcategory WonderWeapons <br> Uses BaseAmmoMaticGun Parent
* `BasePAPWonderWeaponGun`
> Uses Thingcategory PAPWonderWeapons <br> Uses BasePackAPunchGun as Parent

## Damage
* `CodZP_Toxic_Burn`
* `CodZP_Shock`
* `CodZP_Stun_Bullet`
* `CodZP_Frostbite`
* `CodZP_RaygunGreenBomb`
> Recoloured Bomb
* `CodZP_RaygunRedBomb`
> Recoloured Bomb
* `CodZP_RaygunYellowBomb`
> Recoloured Bomb <br> Stopping Power 100 <br> ToxicBuildup severity 0.05

## Hediff
* `CodZP_AcidBurn`
* `CodZP_Electrocute`

## WorkGiver
* `DoBillsPackAPunch`
* `DoBillsWonderWorks`
* `DoBillsAmmoMatic`
* `DoBillsPerkACola`

## Drug
* `CODZP_PerkAColaBase`
* `CODZP_MakeablePerkACola`
> All Drugs use CODZP_MakeablePerkACola as ParentName

## Recipe
* `CodZP_BuyPerkaColas`
> ResearchPrerequisites is PerkACola<br>RecipeUsers is Perk-A-Cola<br>Job String 'Buying drink'<br> Work amount is 50 <br>FixedIngredientFilter is Silver