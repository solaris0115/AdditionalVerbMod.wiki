### VerbProperties_Custom
Custom verbs support the following
- desc: Description of the verb.
- label: The label to be displayed on the Command icon.
- texPath: The location of Command icon's texture.
- accuracy(Touch/Short/Medium/Long): Bonus Accuracy based on distance.  
This allows to decrease or increase statBase Accuracy.  

**VerbProperties_Custom.Accuracy** is treated as a kind of additional accuracy.  
Of course, negative values are also possible.  
However, instead of curved values along the distance, just add a fixed value.  

### How to add
Only need to fill in the existing verb with class and additional information.  

```xml
<desc>description that pops up when you hover your mouse over it.</desc>
<label>Rapid Fire</label>
<texPath>UI/Commands/Pew</texPath>
<accuracyTouch>0.45</accuracyTouch>
<accuracyShort>0.40</accuracyShort>
<accuracyMedium>0.25</accuracyMedium>
<accuracyLong>0</accuracyLong>
```


```xml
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
![](https://github.com/jhjjgu0115/RimStorage/blob/master/Additional/rangeworks.png?raw=true)
