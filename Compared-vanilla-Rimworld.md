Rimworld basically supports only one verb.  
Of course, you can add multiple verbs in weapon.  
But it doesn't work properly.  
Let's take a look at the differences between this mod and vanilla.  

### Vanilla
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