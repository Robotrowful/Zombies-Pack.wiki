Here are two examples of how to create a weapon for this mod.
When creating the weapon make sure to put the gun your upgrading into the costlist 

## Dependency
This method will require you to have this mod as dependency in the about.xml page <br/>
You will need to add this:

```xml
<modDependencies>
  <li>
    <packageId>Robotrowful.CODZombies</packageId>
    <displayName>Call of Duty: Zombies Pack</displayName>
    <steamWorkshopUrl>https://steamcommunity.com/sharedfiles/filedetails/?id=2590363477</steamWorkshopUrl>
    <downloadUrl>https://steamcommunity.com/sharedfiles/filedetails/?id=2590363477</downloadUrl>
  </li>
</modDependencies>
```
after doing so you can create your weapon in a different xml file

``` xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
<ThingDef ParentName="CODZP_BasePackAPunchGun">
	<defName>Gun_Original-PAP</defName>
	<label>Original</label>
	<description>Example</description>
	<graphicData>
		<texPath>Things/Item/Equipment/WeaponRanged/Gun_Original</texPath>
		<graphicClass>Graphic_Single</graphicClass>
	</graphicData>
	<soundInteract></soundInteract>
	<statBases>
		<Mass></Mass>
		<AccuracyTouch></AccuracyTouch>
		<AccuracyShort></AccuracyShort>
		<AccuracyMedium></AccuracyMedium>
		<AccuracyLong></AccuracyLong>
		<RangedWeapon_Cooldown></RangedWeapon_Cooldown>
	</statBases>
	<costList>
		<Gun_Original>1</Gun_Original>
	</costList>
	<verbs>
		<li>
			<verbClass>Verb_Shoot</verbClass>
			<hasStandardCommand>true</hasStandardCommand>
			<defaultProjectile>Bullet_BulletNameHere-PAP</defaultProjectile>
			<warmupTime></warmupTime>
			<range></range>
			<soundCast>CodZP_Shot_PAP</soundCast>
			<soundCastTail>GunTail_Light</soundCastTail>
			<muzzleFlashScale>9</muzzleFlashScale>
		</li>
	</verbs>
	<tools>
		<li>
			<label>grip</label>
			<capacities>
				<li>Blunt</li>
			</capacities>
			<power>9</power>
			<cooldownTime>2</cooldownTime>
		</li>
		<li>
			<label>barrel</label>
			<capacities>
				<li>Blunt</li>
				<li>Poke</li>
			</capacities>
			<power>9</power>
			<cooldownTime>2</cooldownTime>
		</li>
	</tools>
</ThingDef>
<ThingDef ParentName="BaseBullet">
	<defName>Bullet_BulletNameHere-PAP</defName>
	<label>BulletNameHere</label>
	<graphicData>
		<texPath>Things/Projectile/Bullet_Small</texPath>
		<graphicClass>Graphic_Single</graphicClass>
		<shaderType>TransparentPostLight</shaderType>
	</graphicData>
	<projectile>
		<damageDef>Bullet</damageDef>
		<damageAmountBase></damageAmountBase>
		<speed></speed>
	</projectile>
</ThingDef>
</Defs>
```


 

## Patch
This method is very similar to previous but everything can be done within a single file

``` xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
 
    <Operation Class="PatchOperationFindMod">
    <mods><li>Call of Duty: Zombies Pack</li></mods>
    <match Class="PatchOperationSequence">
    <operations>
    <li Class="PatchOperationAdd">
    <xpath>/Defs</xpath>
    <value>

<ThingDef ParentName="CODZP_BasePackAPunchGun">
	<defName>Gun_Original-PAP</defName>
	<label>Original</label>
	<description>Example</description>
	<graphicData>
		<texPath>Things/Item/Equipment/WeaponRanged/Gun_Original</texPath>
		<graphicClass>Graphic_Single</graphicClass>
	</graphicData>
	<soundInteract></soundInteract>
	<statBases>
		<Mass></Mass>
		<AccuracyTouch></AccuracyTouch>
		<AccuracyShort></AccuracyShort>
		<AccuracyMedium></AccuracyMedium>
		<AccuracyLong></AccuracyLong>
		<RangedWeapon_Cooldown></RangedWeapon_Cooldown>
	</statBases>
	<costList>
		<Gun_Original>1</Gun_Original>
	</costList>
	<verbs>
		<li>
			<verbClass>Verb_Shoot</verbClass>
			<hasStandardCommand>true</hasStandardCommand>
			<defaultProjectile>Bullet_BulletNameHere-PAP</defaultProjectile>
			<warmupTime></warmupTime>
			<range></range>
			<soundCast>CodZP_Shot_PAP</soundCast>
			<soundCastTail>GunTail_Light</soundCastTail>
			<muzzleFlashScale>9</muzzleFlashScale>
		</li>
	</verbs>
	<tools>
		<li>
			<label>grip</label>
			<capacities>
				<li>Blunt</li>
			</capacities>
			<power>9</power>
			<cooldownTime>2</cooldownTime>
		</li>
		<li>
			<label>barrel</label>
			<capacities>
				<li>Blunt</li>
				<li>Poke</li>
			</capacities>
			<power>9</power>
			<cooldownTime>2</cooldownTime>
		</li>
	</tools>
</ThingDef>
<ThingDef ParentName="BaseBullet">
	<defName>Bullet_BulletNameHere-PAP</defName>
	<label>BulletNameHere</label>
	<graphicData>
		<texPath>Things/Projectile/Bullet_Small</texPath>
		<graphicClass>Graphic_Single</graphicClass>
		<shaderType>TransparentPostLight</shaderType>
	</graphicData>
	<projectile>
		<damageDef>Bullet</damageDef>
		<damageAmountBase></damageAmountBase>
		<speed></speed>
	</projectile>
</ThingDef>

    </value>
    </li>
    </operations>
    </match>
    </Operation>
</Patch>
```

## Weapon Stat Scaling
Usually when creating Pack a punch weapons these stats are changed, even else would be the same from the gun you're adapting

```
Damage is multiplied by 2
ticksBetweenBurstShots is halved then round up to nearest whole number
All Accuracies are increase by 15%
RangedWeapon_Cooldown is reduced by 20%
warmupTime is reduced by 10%
Range is increased by 20%
Bullet Speed is increased by 20%
```
 

