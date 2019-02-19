### What is Comp_VerbSaveable
**Comp_VerbSaveable** remembers the verb of the last used weapon.

### How to add
Just add it to Weapon's Comps list.

```xml
<ThingDef ParentName="BaseHumanMakeableGun">
	...
	<statBases/>
	<costList/>
	<comps>
		<li>
			<compClass>AdditionalVerb.Comp_VerbSaveable</compClass>
		</li>
	</comps>
	<verbs/>
	...
```