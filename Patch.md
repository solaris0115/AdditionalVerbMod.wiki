### Compatibility Patch
If you want to support this mod at the same time as vanilla, you need to patch it.  

### Base
Below is a basic patch framework.  
```xml
	<Operation Class="PatchOperationFindMod">
		<mods>
			<li>Additional Verb Mod</li>
		</mods>
		<match Class="PatchOperationSequence">
			<success>Always</success>
			<operations>
				...
			</operations>
		</match>
	</Operation>
```
### Add Comp_VerbSaveable
The patching method depends on whether have Comps in your custom weapon Def.

#### Comps exist
```xml
<li Class="PatchOperationAdd">
	<xpath>*/ThingDef[defName="Gun_AssaultRifle"]/comps</xpath>
	<value>
		<li>
			<compClass>AdditionalVerb.Comp_VerbSaveable</compClass>
		</li>
	</value>
</li>
```
#### Comps doesn't exist
```xml
<li Class="PatchOperationAdd">
	<xpath>*/ThingDef[defName="Gun_AssaultRifle"]</xpath>
	<value>
		<comps>
			<li>
				<compClass>AdditionalVerb.Comp_VerbSaveable</compClass>
			</li>
		</comps>
	</value>
</li>
```

### Add VerbProperties_Custom
Add a new verb at the same time as patching existing vanilla verbs.

#### Replace vanilla verb
Points is include `<verbs>`.

```xml
<li Class="PatchOperationReplace">
	<xpath>*/ThingDef[defName="Gun_AssaultRifle"]/verbs</xpath>
	<value>
		<verbs>
			<li Class="AdditionalVerb.VerbProperties_Custom">
				...
				<desc>Pew Pew Pew</desc>
				<label>Rapid Fire</label>
				<texPath>UI/Commands/Pew</texPath>
				<accuracyTouch>0.45</accuracyTouch>
				<accuracyShort>0.40</accuracyShort>
				<accuracyMedium>0.25</accuracyMedium>
				<accuracyLong>0</accuracyLong>
			</li>
		</verbs>
	</value>
</li>
```
#### Add New Verb
Perform additional operations after patching.

```xml
<li Class="PatchOperationAdd">
	<xpath>*/ThingDef[defName="Gun_AssaultRifle"]/verbs</xpath>
	<value>
		<li Class="AdditionalVerb.VerbProperties_Custom">
			...
			<desc>Precisely Pew</desc>
			<label>Precisely Fire</label>
			<texPath>UI/Commands/Snipe</texPath>
			<accuracyTouch>0.0</accuracyTouch>
			<accuracyShort>0.10</accuracyShort>
			<accuracyMedium>0.20</accuracyMedium>
			<accuracyLong>0.50</accuracyLong>
		</li>
	</value>
</li>
```

### Total

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>
	<!-- Patch Sample -->
	<Operation Class="PatchOperationFindMod">
		<mods>
			<li>Additional Verb Mod</li>
		</mods>
		<match Class="PatchOperationSequence">
			<success>Always</success>
			<operations>
				<li Class="PatchOperationAdd">
					<xpath>*/ThingDef[defName="Gun_AssaultRifle"]</xpath>
					<value>
						<comps>
							<li>
								<compClass>AdditionalVerb.Comp_VerbSaveable</compClass>
							</li>
						</comps>
					</value>
				</li>
				<li Class="PatchOperationReplace">
					<xpath>*/ThingDef[defName="Gun_AssaultRifle"]/verbs</xpath>
					<value>
						<verbs>
							<li Class="AdditionalVerb.VerbProperties_Custom">
								<verbClass>Verb_Shoot</verbClass>
								<hasStandardCommand>true</hasStandardCommand>
								<defaultProjectile>Bullet_ChargeBlasterHeavy</defaultProjectile>
								<warmupTime>1.0</warmupTime>
								<range>31.9</range>
								<burstShotCount>4</burstShotCount>
								<ticksBetweenBurstShots>10</ticksBetweenBurstShots>
								<soundCast>Shot_AssaultRifle</soundCast>
								<soundCastTail>GunTail_Medium</soundCastTail>
								<muzzleFlashScale>9</muzzleFlashScale>
								<desc>Pew Pew Pew</desc>
								<label>Rapid Fire</label>
								<texPath>UI/Commands/Pew</texPath>
								<accuracyTouch>0.45</accuracyTouch>
								<accuracyShort>0.40</accuracyShort>
								<accuracyMedium>0.25</accuracyMedium>
								<accuracyLong>0</accuracyLong>
							</li>
						</verbs>
					</value>
				</li>
				<li Class="PatchOperationAdd">
					<xpath>*/ThingDef[defName="Gun_AssaultRifle"]/verbs</xpath>
					<value>
						<li Class="AdditionalVerb.VerbProperties_Custom">
							<verbClass>Verb_Shoot</verbClass>
							<hasStandardCommand>true</hasStandardCommand>
							<defaultProjectile>Bullet_InfernoCannon</defaultProjectile>				
							<forcedMissRadius>1</forcedMissRadius>
							<warmupTime>2.0</warmupTime>
							<range>44.9</range>
							<burstShotCount>2</burstShotCount>
							<ticksBetweenBurstShots>30</ticksBetweenBurstShots>
							<soundCast>Shot_AssaultRifle</soundCast>
							<soundCastTail>GunTail_Medium</soundCastTail>
							<muzzleFlashScale>10</muzzleFlashScale>
							<desc>Precisely Pew</desc>
							<label>Precisely Fire</label>
							<texPath>UI/Commands/Snipe</texPath>
							<accuracyTouch>0.0</accuracyTouch>
							<accuracyShort>0.10</accuracyShort>
							<accuracyMedium>0.20</accuracyMedium>
							<accuracyLong>0.50</accuracyLong>
						</li>
					</value>
				</li>
			</operations>
		</match>
	</Operation>
</Patch>
```
