
This page is meant to expose a list of rewards planned for each side of the Coalition campaign.

## Rewards Summary

### Heliarch side

- Ability to purchase all existing Heliarch ships and outfits;

- Unlocks new outfits: Heliarch Mortar (very long range turret that deals high damage and knockback), Chainshot and Chainshot Turret (slowing damage gun and turret), stronger generator;

- High salary, extremely high flat bonus (and a commemorative medal maybe?) to beat the final fight (be that the Balaur boss ship, or a fleet boss fight) in the first encounter;

- The player will be allowed to “order” 1 Heliarch Avenger (Superheavy), and unlimited purchase access to Heliarch Abettors (Drones for the Avenger to carry).

### Lunarium side

- Decoy Plating, Refuelling Module, Shield Refactor Module, Recovery Module(Small and Large) Deadlocked Kinetic Battery (burst-fire AM), heat damage rocket launcher (need a name), Shrapnel Carbine (gun with piercing that uses ammo), Fogweaver (ion AoE flamethrower), new generators (moon-themed);

- Access to the Quarg ringworld teleport array, which effectively acts as a fast travel mechanism, allowing instant travel from any complete ringworld to the other, which also means granting access to the Quarg home region;

- Remain friendly with the Quarg;

- The Lunarium will develop several warships of their own, and the player will be allowed to purchase them. The ships will not be quite as powerful as Heliarch ships, but should still be noticeably above T2 ships.


## Heliarch Rewards

### Outfits

```
outfit "Hero of the Coalition"
	category "Special"
	thumbnail "outfit/coalition medal"
	description "A platinum nine-pointed star, with golden engravings in the shape of Coalition space, and a collection of small gemstones positioned where each of the three species' homeworlds and each of the three ringworlds would be."
	description "	The highest distinction awarded by the Heliarch state, this particular medal is the first to have been granted to a human. On its back, the words 'For the heroic feats of <first> <last>, protector of our Coalition' are carved into the metallic piece."
```

<img width="600" height="1000" alt="medal" src="https://github.com/user-attachments/assets/94fc2444-f737-40be-995c-855ad28f0b7d" />

```
outfit "Heliarch Mortar"
	category "Turrets"
	licenses
		Heliarch
	cost 4258000
	thumbnail "outfit/heliarch mortar"
	"mass" 48
	"outfit space" -48
	"weapon capacity" -48
	"turret mounts" -1
	"required crew" 1
	weapon
		sprite "projectile/mortar"
			"frame rate" 20
			rewind
		"hardpoint sprite" "hardpoint/heliarch mortar"
		"hardpoint offset" 12.
		sound "mortar"
		"hit effect" "mortar impact"
		"hit effect" "mortar fragment" 30
		"safe"
		"stream"
		"inaccuracy" 0
		"turret turn" .8
		"velocity" 8
		"random velocity" 3
		"lifetime" 150
		"reload" 90
		"firing energy" 825
		"firing heat" 983
		"firing force" 10
		"hit force" 1700
		"shield damage" 1337
		"hull damage" 1673
		"blast radius" 100
	description "The Mortar is the most recent marvel of Heliarch engineering, capable of delivering devastating shots across vast distances, all while maintaining impeccable accuracy. The weapon generates so much recoil, however, that the absorbers put in place to stabilize the turret make it very slow to turn."

effect "mortar impact"
	sprite "effect/finisher impact"
		"no repeat"
		"frame rate" 20
	"lifetime" 13
	sound "explosion huge"
	"random spin" 20
	"random velocity" 2
	"velocity scale" 0

effect "mortar fragment"
	sprite "effect/explosion/small"
		"no repeat"
		"frame rate" 20
	"random frame rate" 20
	"lifetime" 20
	"random angle" 360
	"random spin" 1
	"random velocity" 3
	"velocity scale" 1
```

<img width="600" height="600" alt="mortar" src="https://github.com/user-attachments/assets/5b85af87-76db-4a66-bcc2-924896409924" />

```
Gravchain?
outfit "Chainshot Turret"
	category "Turrets"
	licenses
		Heliarch
	cost 3544000
	thumbnail "outfit/chainshot turret"
	"mass" 27
	"outfit space" -27
	"weapon capacity" -27
	"required crew" 1
	"turret mounts" -1
	weapon
		sprite "projectile/chain"
		"hardpoint sprite" "hardpoint/chainshot turret"
		"hardpoint offset" 14.
		sound "posbeam"
		"hit effect" "blaster impact"
		"inaccuracy" 0
		"turret turn" 2.4
		"velocity" 8
		#"acceleration" 2
		#"drag" .2
		"turn" -40
		"lifetime" 75
		"reload" 1
		"firing energy" 4.8
		"firing heat" 3.8
		"shield damage" 5.1
		"hull damage" 5.6
		"slowing damage" .75
		#"blast radius" 8
	description "Given the movement freedom of a turret base, the Chainshot can serve its purpose of slowing down enemy ships even better."

outfit "Chainshot"
	category "Guns"
	licenses
		Heliarch
	cost 2291000
	thumbnail "outfit/chainshot"
	"mass" 18
	"outfit space" -18
	"weapon capacity" -18
	"gun ports" -1
	weapon
		sprite "projectile/chain"
		sound "posbeam"
		"hit effect" "blaster impact"
		"inaccuracy" 0
		"velocity" 8
		#"acceleration" 2
		#"drag" .2
		"turn" -40
		"lifetime" 75
		"reload" 1
		"firing energy" 4.8
		"firing heat" 3.8
		"shield damage" 5.1
		"hull damage" 5.6
		"slowing damage" .75
		#"blast radius" 8
	description "This weapon generates a long string of 'chains' that upon hitting their target start locking it in place, greatly reducing a ship's chance of dodging other Heliarch weapons."
```

```
outfit "Incandescent Core"
	category "Power"
	licenses
		Heliarch
	cost 32841000
	thumbnail "outfit/incandescent core"
	"mass" 184
	"outfit space" -156
	"energy generation" 42
	"heat generation" 75
	"solar collection" 11
	description "While the Heliarch still haven't managed to reverse engineer the absurdly efficient Quarg generators, when they needed a greater power source they turned to a mix of their own reactors and a large array of solar collectors on the outside of the ship."
```

### Ships

```
ship "Heliarch Avenger"
	sprite "ship/heliarch avenger"
	thumbnail "thumbnail/heliarch avenger"
	attributes
		category "Superheavy"
		licenses
			Heliarch
		"cost" 98765000
		"shields" 193000
		"hull" 145000
		"required crew" 186
		"bunks" 249
		"mass" 1490
		"drag" 22
		"heat dissipation" .46
		"ion protection" .5
		"fuel capacity" 500
		"cargo space" 92
		"outfit space" 1416
		"weapon capacity" 528
		"engine capacity" 182
		"finisher capacity" 360
		weapon
			"blast radius" 500
			"shield damage" 16000
			"hull damage" 8000
			"hit force" 12000
	outfits
		"Hyperdrive"
		"Finisher Pod" 6
		"Finisher Torpedo" 600
		"Large Reactor Module"
		"Incandescent Core"
		"Cooling Module" 6
		"Scanning Module" 5
		"Small Thrust Module"
		"Large Thrust Module" 3
		"Large Steering Module" 3
		"Chainshot Turret" 2
		"Heavy Battery Module"
		"Large Battery Module"
		"Heliarch Mortar" 3
		"Overclocked Repair Module" 5
		"Overcharged Shield Module" 4
	engine 0 232.5 .8
	engine 44.5 234 1
	engine -44.5 234 1
	engine 86 236 .4
	engine -86 236 .4
	gun 17 -251.5 "Finisher Pod"
	gun -17 -251.5 "Finisher Pod"
	gun 48 -241 "Finisher Pod"
	gun -48 -241 "Finisher Pod"
	gun 80.5 -228 "Finisher Pod"
	gun -80.5 -228 "Finisher Pod"
	// ADD 2-3 MORE TURRET HARDPOINTS
	turret 18.5 170.5 "Chainshot Turret"
	turret -18.5 170.5 "Chainshot Turret"
	turret 0 112.5 "Heliarch Mortar"
	turret 0 3 "Heliarch Mortar"
	turret 0 -187.5 "Heliarch Mortar"
	drone 69 -48 under
	drone -69 -48 under
	drone 35 -36.5 under
	drone -35 -36.5 under
	drone 49.5 -10 under
	drone -49.5 -10 under
	drone 51.5 -70.5 under
	drone -51.5 -70.5 under
	drone 0 21 under
	drone 0 -17 under
	drone 0 -25 under
	drone 0 -47 under
	explode "tiny explosion" 180
	explode "small explosion" 100
	explode "medium explosion" 80
	explode "large explosion" 70
	explode "huge explosion" 30
	"final explosion" "final explosion large"
	description "Even with all the resources at their disposal, it still takes the Heliarchs many years to build each of these colossal warships, due to the absurd amount of personnel required to keep watch over the engineering project, and the arduous process of gathering the materials used to construct their hull plating, found only in the innermost part of a planet's crust."
	description "	All the efforts put into each Avenger are well rewarded though, as the ship is extremely resilient, has ample room for customizing outfits, space for a large squadron of drones, and even a dedicated storage area for Finisher Torpedoes."
```

<img width="450" height="540" alt="heliarchAvenger" src="https://github.com/user-attachments/assets/04437a98-dd9a-4a78-9b85-223552d6b973" />

```
ship "Heliarch Abettor"
	sprite "ship/heliarch abettor"
	thumbnail "thumbnail/heliarch abettor"
	attributes
		category "Drone"
		licenses
			Heliarch
		"cost" 716000
		"shields" 1800
		"hull" 3200
		"mass" 27
		"drag" .8
		"heat dissipation" 1.05
		"outfit space" 70
		"weapon capacity" 12
		"engine capacity" 16
		weapon
			"blast radius" 5
			"shield damage" 80
			"hull damage" 40
			"hit force" 75
	outfits
		"Bombardment Cannon"
		"Small Shield Module"
		"Small Repair Module"
		"Large Collector Module"
		"Small Battery Module"
		"Small Thrust Module"
		"Small Steering Module"
	engine 7 31 .9
	engine -7 31 .9
	gun 0 -31.5
	explode "tiny explosion" 15
	description "This sturdy drone was made to bolster the arsenal of the Avenger, providing extra firepower that isn't hindered by the main ship's abysmal maneuverability."
```

<img width="160" height="280" alt="heliarch abettor sprite" src="https://github.com/user-attachments/assets/a38f6a1c-fe41-499c-8f92-818390f11825" />

<img width="400" height="400" alt="heliarch abettor thumb" src="https://github.com/user-attachments/assets/82235342-88c1-48a7-a936-846d8b8c6b42" />

## Lunarium Rewards

### Outfits

```
outfit "Shrapnel Carbine"
	category "Guns"
	cost 398000
	thumbnail "outfit/shrapnel carbine"
	"mass" 14
	"outfit space" -14
	"weapon capacity" -14
	"gun ports" -1
	"shrapnel capacity" 300
	weapon
		sound "shrapnel"
		ammo "Shrapnel Charges"
		"inaccuracy" 3
		"velocity" 20
		"reload" 45
		"firing energy" 125
		"firing heat" 89
		"submunition" "shrapnel" 9
	description "In facing enemies with a far greater number of very resilient ships, the Resistance developed the Carbine, a weapon that energizes the loaded shrapnel before firing them at incredible speeds, allowing a portion of the cheap projectiles to bypass defensive shields. When used in tandem with a weapon that temporarily incapacitates a target, it's a fearsome weapon that can be used to safely take down otherwise much too powerful foes."

outfit "shrapnel"
	weapon
		sprite "projectile/shrapnel"
			"frame rate" idk
			"no repeat"
		"hit effect" "shrapnel impact"
		"inaccuracy" 22
		"random velocity" 2
		"lifetime" 15
		"shield damage" 76
		"hull damage" 112
		"piercing" .25

outfit "Shrapnel Charges"
	category "Ammunition"
	cost 12
	thumbnail "outfit/shrapnel charges"
	"mass" .005
	"shrapnel capacity" -1
	description "These thin shells contain many small metal pieces designed to lay waste to a ship's hull, serving as little more than just a convenient way to load the projectiles into the Shrapnel Carbine."

outfit "Shrapnel Boxes"
	plural "Shrapnel Boxes"
	category "Ammunition"
	cost 35000
	thumbnail "outfit/shrapnel storage"
	"mass" 3
	"outfit space" -7
	"shrapnel capacity" 700
	ammo "Shrapnel Charge"
	description "Shrapnel Boxes are used to store extra ammunition for Shrapnel Carbines."
```

<img width="560" height="560" alt="shrapnel carbine" src="https://github.com/user-attachments/assets/a50cda84-2f8d-433e-a099-11bc43958f2e" />

<img width="560" height="400" alt="shrapnel charges" src="https://github.com/user-attachments/assets/efd9f2de-1ef4-4c97-b988-febb8881924b" />


```
outfit "Fogweaver"
	category "Secondary Weapons"
	cost 1810000
	"mass" 21
	"outfit space" -21
	"weapon capacity" -21
	"gun ports" -1
	weapon
		sprite "effect/"
			"frame rate" 60
			"no repeat"
		sound ""
		icon "icon/"
		"submunition" "ion fog"
		"inaccuracy" 28
		"velocity" 8
		"lifetime" 7
		"reload" 1
		"firing energy" 3.4
		"firing fuel" .1
		"firing heat" 1.1
	description "Lunarium Ion flamethrower Rosmarinus thing"

outfit "ion fog"
	weapon
		sprite "projectile/ion fog"
		"hit effect" ""
		"die effect" ""
		"inaccuracy" 14
		"random velocity" 3
		"lifetime" 90
		"random lifetime" 15
		"shield damage" 5
		"hull damage" 2
		"ion damage" .21
```

```
outfit "Deadlocked Kinetic Battery"
	category "Turrets"
	cost 1955000
	thumbnail "outfit/deadlocked kinetic battery"
	"mass" 51
	"outfit space" -51
	"weapon capacity" -51
	"turret mounts" -1
	weapon
		"hit effect" "deadlocked kinetic battery"
		"hardpoint sprite" "hardpoint/deadlocked kinetic battery"
		"hardpoint offset" 4.
		"stream"
		"anti-missile" 69
		"velocity" 500
		"lifetime" 1
		"reload" 40
		"burst count" 7
		"burst reload" 2
		"firing energy" 67
		"firing heat" 80
	description "The most dangerous of all Heliarch weapons, the Finisher Pods were the biggest threat the Resistance had to face whenever they had to break through a blockade."
	description "	Improving upon the human anti-missile systems they were given, the Resistance developed this extremely effective kinetic battery to counter the Finisher Torpedoes. After firing a burst of seven shots, however, the turret needs a long period to reload, so having only one of them can be risky."
```

```
outfit "Infernal Launcher"
	category "Secondary Weapons"
	cost 921000
	thumbnail "outfit/infernal launcher"
	"mass" 23
	"outfit space" -23
	"weapon capacity" -23
	"required crew" 1
	"gun ports" -1
	"infernal rocket capacity" 8
	weapon
		sprite "projectile/infernal rocket"
			"frame rate" 2
			"no repeat"
		sound "torpedo"
		ammo "Infernal Rocket"
		icon "icon/emp"
		"fire effect" "infernal rocket fire" 5
		"hit effect" "nuke explosion"
		"hit effect" "infernal ring" 30
		"hit effect" "infernal flames" 20
		"die effect" "tiny explosion"
		"stream"
		"reload" 535
		"firing energy" 40
		"firing heat" 16000
		"inaccuracy" 4
		"lifetime" 200
		"velocity" 6
		"acceleration" .8
		"drag" .1
		"turn" 1
		"homing" 1
		"radar tracking" .3
		"shield damage" 80
		"hull damage" 190
		"heat damage" 48000
		"hit force" 10
		"missile strength" 5
	description "hawt"

outfit "Infernal Rocket"
	category "Ammunition"
	cost 9001
	thumbnail "outfit/infernal rocket"
	"mass" 1
	"infernal rocket capacity" -1
```

```
outfit "Crescent Reactor Module"
	category "Power"
	cost 4980000
	thumbnail "outfit/crescent reactor module"
	"mass" 35
	"outfit space" -35
	"energy generation" 7.5
	"heat generation" 13.6

outfit "Gibbous Reactor Module"
	category "Power"
	cost 16230000
	thumbnail "outfit/gibbous reactor module"
	"mass" 89
	"outfit space" -89
	"energy generation" 19.9
	"heat generation" 34.1

outfit "Fullmoon Core"
	category "Power"
	cost 29770000
	thumbnail "outfit/fullmoon core"
	"mass" 142
	"outfit space" -142
	"energy generation" 32.9
	"heat generation" 54.3
```

### Ships

```
ship "Saryd Pioneer"
	sprite "ship/saryd pioneer"
	thumbnail "thumbnail/saryd pioneer"
	attributes
		category "Medium Warship"
		"cost" 31572000
		"shields" 52900
		"hull" 33200
		"required crew" 53
		"bunks" 139
		"mass" 690
		"drag" 13.1
		"heat dissipation" .50
		"fuel capacity" 1600
		"cargo space" 130
		"outfit space" 685
		"weapon capacity" 222
		"engine capacity" 165
		"radar jamming" 25
		"scan interference" 9
		"force protection" .5
		"ion protection" .25
		"shield protection" .2
		"slowing protection" 1
		"ion resistance" 2
		weapon
			"blast radius" 200
			"shield damage" 4000
			"hull damage" 2000
			"hit force" 3000
	outfits
		"Large Collector Module"
		"Small Collector Module" 3
		"Large Battery Module"
		"Large Shield Module"
		"Small Repair Module" 2
		"Large Thrust Module" 2
		"Small Thrust Module" 3
		"Large Steering Module" 2
		"Small Steering Module"
		"Hyperdrive"
	engine -24 176 .6
	engine -11 181 .8
	engine 11 181 .8
	engine 24 176 .6
	gun -23 -104
	gun 23 -104
	turret -17 -104
	turret 17 -104
	turret 0 -96
	turret 0 157
	explode "small explosion" 20
	explode "medium explosion" 30
	explode "large explosion" 10
	explode "huge explosion" 10
	"final explode" "final explosion large" 1
	description "Millenia ago, these warships were the bulk of the Coalition forces that fought off the Quarg. Forgotten to history for thousands of years, the Pioneer's renaissance finally happened when the Lunarium was in need of a more durable combat ship."

ship "Kimek Thicket"
	sprite "sprite/kimek thicket"
	thumbnail "thumbnail/kimek thicket"
	attributes
		category "Light Warship"
		"cost" 22607000
		"shields" 30200
		"hull" 13200
		"required crew" 39
		"bunks" 398
		"mass" 630
		"drag" 9
		"heat dissipation" .57
		"fuel capacity" 900
		"cargo space" 71
		"outfit space" 579
		"weapon capacity" 288
		"engine capacity" 136
		"radar jamming" 10
		"force protection" 1
		"heat protection" .5
		"slowing protection" 2
		"slowing resistance" 1

ship "Arach Goliath"
	sprite "ship/arach goliath"
	thumbnail "thumbnail/arach goliath"
	attributes
		category "Heavy Warship"
		"cost" 40984000
		"shields" 47300
		"hull" 89900
		"required crew" 65
		"bunks" 104
		"mass" 750
		"drag" 20
		"heat dissipation" .5
		"fuel capacity" 500
		"cargo space" 37
		"outfit space" 910
		"weapon capacity" 352
		"engine capacity" 157
		"force protection" 4
		"hull protection" 1.5
		"ion protection" 1
		"ion resistance" 3
```

### Ship Naming Schemes

The idea for “Saryd Pioneer”, “Kimek Thicket” and “Arach Goliath” was to have the mainline warships of each species be in line with their civilian ship counterparts’ naming scheme (explorer titles for Saryds, pointy sticks for Kimek, and the idea of large/spacious things/beings for the Arachi).

```
SUGGESTION -- GG gamer XD#5054 -- SUGGESTION
		The only names that I could think of is only limited to non combined species.
		With saryd warships being related to cavalry types like cuirasser, dragoon, lancer, hussar, cataprach and etc. Though I am not sure how it would fit into thier lore. Then for the arachi thier warships would be named after hunting strategies like trapper, weaver, ambusher and brawler. But I am completely stumped for the kimek
	I finally thought of an idea for the naming scheme for the kimek warships, as they have the largest number of inhabitants compared to the others the names would be based on population centers less commonly used names.
		cottage (house)
		hamlet/thorp (village)
		borough (town)
		metropolis/megalopolis/conurbation (city)
		canton/sector (province)
		Commonwealth/Federation/union (Country)
```
