## Compare with vanilla
Rimworld basically supports only one verb. Of course, you can add multiple verbs in weapon. But it doesn't work properly.  
Let's take a look at the differences between this mod and vanilla.     

-------------------------------------------------------
### Vanilla
Let's try adding two verbs.  

- First verb has **4 burst shots** & **medium range**.  
- Second verb has **2 burst shot** & **long range**.  

Below is additional verb in vanilla style.  
```xml
<Comps/>
<verbs>
	<li>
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
	</li>
	<li>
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
	</li>
</verbs>
```
#### MouseOver Event & Command UI
![](https://github.com/jhjjgu0115/RimStorage/blob/master/Additional/RangeBug.png?raw=true)  
You can see two ranges at the same time on one button.  
#### Start Targeting
![](https://github.com/jhjjgu0115/RimStorage/blob/master/Additional/onlyoneverb.png?raw=true)  
If you click command button and aim, only first verb will be selected.  

If just add the verb as above, you can see that it doesn't work properly.  
Also share the accuracy of the range with both verb.  
  

-------------------------------------------------------

### Additional Verb Mod
Let's try adding two verbs with Additional Verb Mod.   
We will add these two.  
  
- **Component**: AdditionalVerb.Comp_VerbSaveable
- **VerbProperties**: AdditionalVerb.VerbProperties_Custom
- **Additional info**: description, label, customtexture, accuracy

#### Comp_VerbSaveable
```xml
<comps>
	<li>
		<compClass>AdditionalVerb.Comp_VerbSaveable</compClass>
	</li>
</comps>
```
#### Comp_VerbSaveable
```xml
<verbs>
	<li Class="AdditionalVerb.VerbProperties_Custom">
		. . .		
		<desc>Pew Pew Pew</desc>
		<label>Rapid Fire</label>
		<texPath>UI/Commands/Pew</texPath>
		<accuracyTouch>0.45</accuracyTouch>
		<accuracyShort>0.40</accuracyShort>
		<accuracyMedium>0.25</accuracyMedium>
		<accuracyLong>0</accuracyLong>
	</li>
	<li Class="AdditionalVerb.VerbProperties_Custom">
		. . .
	</li>
</verbs>
```

#### Total
```xml
<comps>
	<li>
		<compClass>AdditionalVerb.Comp_VerbSaveable</compClass>
	</li>
</comps>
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
</verbs>

```
#### MouseOver Event & Command UI
![](https://github.com/jhjjgu0115/RimStorage/blob/master/Additional/rangeworks.png?raw=true)    
You can see the button for newly added verb and it works as expected.  
#### Start Targeting
![](https://github.com/jhjjgu0115/RimStorage/blob/master/Additional/StartTargetingWorks.png?raw=true)    
Also targeting works same as the verb assigned.  

If just add the verb as above, you can see that it doesn't work properly.  
Also share the accuracy of the range with both verb.   
Each accuracy rate or dscription, icon also works properly.  