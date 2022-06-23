A framework created by Danimineiro that allows random items to be generated from crafting at the mystery box

## ItemReplacerDefs

```xml
<MysteryBoxFrameWork.ItemReplacerDef>
	<defName></defName>
	<targetItem></targetItem>
	<qualityGenerator></qualityGenerator>
	<producedItems>
	</producedItems>
	<allowedStuffs>
	</allowedStuffs>
</MysteryBoxFrameWork.ItemReplacerDef>
```

### targetItem
When a item's defname that matches the targetItem is crafted it will replace an item with a different item from the producedItems Defs 

### qualityGenerator 

If no qualityGenerator is set everything is defaulted as normal however you can change that by creating a Set quality from these values 
>BaseGen
>
>Reward
>
>Gift
>
>Super
>
>Trader

### producedItems
A weighted list that defines what item and the chances of obtaining it, higher weight values means a greater chance of obtaining that item
The weight Value is defined between the two defnames

Example:
```xml
<producedItems>
	<Gun_Revolver>7</Gun_Revolver>
	<Gun_Autopistol>4</Gun_Autopistol>
	<Gun_MachinePistol>1</Gun_MachinePistol>
</producedItems>
```

### allowedStuffs
Similar to producedItems but is used for items that require materials 

Example:
```xml
<allowedStuffs>
	<WoodLog>10</WoodLog>
	<Silver>8</Silver>
	<Steel>5</Steel>
	<Uranium>2</Uranium>
	<Plasteel>2</Plasteel>
	<Gold>1</Gold>
</allowedStuffs>
```

## Patching

```xml
<Patch>
    <Operation Class="PatchOperationFindMod">
    <mods><li>ModName</li></mods>
    <match Class="PatchOperationSequence">
    <operations>
      <li Class="PatchOperationAdd">
        <xpath>Defs/MysteryBoxFrameWork.ItemReplacerDef[defName="Replacer_RandomWeapons"]/producedItems</xpath>
        <value>
          <DefName>Weight</DefName>
          <DefName>Weight</DefName>
          <DefName>Weight</DefName>
        </value>
      </li>
    </operations>
    </match>
    </Operation>
</Patch>
```
This simple patch will add new weapon into the Random Weapon bill from this mod 
All you'll need to change is the ModName, DefName & Weight to suit your needs
