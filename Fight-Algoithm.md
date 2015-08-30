# Vitals
## consciousness
* damage fraction increased by **vulnerability** of defender
* damage modified by **power score**
* regenerated based on **recovery** at round end
* regenerated based on **recovery** when **dazed**
* fight stopped if <0
* round winner is one with more consciousness

## positioning
* regenerated fully at round end
* damage fraction decreased by **vulnerability** of defender
* damage modified by **power score**
* creates **pinned** status when less than 0
* regenerated based on **grappling/pocket/striking** depending on **range**

## cardio
* pay **idle cardio** in **movement** step 
* pay **initiation cardio** in **initiation** step
* regenerate at turn end based on **recovery**
* starting and max determined by **endurance**
* **gassed** status if cardio less than 0

## bloodied 
* adds injuries at intervals.
* one of bloodied nose, bloodied vision, bruised leg, bruised torso at interval 1
* taking more damage at interval 1 may add more injuries
* interval 2 upgrade interval 1 injury -> broken nose, broken orbital bone, fractured leg, broken rib.
* interval 3 upgrade -> mask of blood, broken leg, ruptured organ, 
* interval 4 upgrade -> death

# Injuries
* increases chance to quit
* Doctor stoppages at lvl 3-4

## Nose
* Level 1 - bloody nose
* Level 2 - broken nose
* Level 3 - missing nose
* Level 4 - death
* reduces cardio regen between rounds

## Eyes
* Level 1 - bloodied vision
* Level 2 - broken orbital
* Level 3 - mask of blood
* Level 4 - death
* reduces reflex and accuracy

## body
* Level 1 - bruised torso 
* Level 2 - broken rib
* Level 3 - ruptured organ
* Level 4 - death
* reduces cardio regen within a round and positioning regen at close range

## legs
* Level 1 - bruised leg
* Level 2 - fractured leg
* Level 3 - leg piercing out
* Level 4 - death
* reduces movement

## hands
* Level 1 - sprained finger
* Level 2 - broken hand
* Level 3 - finger piercing out
* Level 4 - death

## feet
* Level 1 - sprained ankle
* Level 2 - broken foot
* Level 3 - ankle ripped open
* Level 4 - death
* reduces movement and positioning regen at medium or far range

# State Parameters

## distance
* **distance** - **optimal range** influences **initiation score** 
* modified by each fighters **movement**
* regenerated to 100 at turn end

## movement
* locked when **pinned** or **gassed**
* move toward **optimal range **(33/66/99) by distance from **optimal range**/2


## initiation score
* base is gameplan initiation frequency
* modified by optimal distance

## power score
* randomly generated

##speed score
* randomly generated

##accuracy score
* increased when offense has **predict** status

##evasion score
* decreased when defense has **gassed** status

##reflex score
* increased when defense has **predict** status
* decreased when defense has **gassed** status

##vulnerability
* fractions damage taken by defender
* high vulnerability increases fraction of damage going to consciousness
* low vulnerability increases fraction of damage going to positioning
* increased with **fumble** status
* increased with **gassed** status

# Statuses

## dazed 
* occurs when low on **consciousness**
* starts consciousness regeneration within a round as function of **recovery**
* reduces accuracy and reflex score

## stunned
* Can be stunned by Jumping Strike
* cannot recover **positioning**, gain **initiation score** or **move** while **stunned**

## pinned
* occurs when positioning < 0
* locks fighters **movement** and **initiation score** increase

## gassed
* occurs when **cardio** < 0
* reduces **reflex** and **evasion** score 
* locks fighters **initiation score** increase
* locks the ability for a fighter to counter

## fumble - offense
* occurs when gameplan **difficulty** (rand(33/66/99)) is greater than gameplan **experience_as**
* takes away gameplan bonuses to skills

## fumble - defense
* occurs when gameplan **difficulty** (rand(33/66/99)) is greater than gameplan **experience_as**
* increases **vulnerability**
* takes away gameplan bonuses to skills

## predict - offense
* occurs when **experience_against** - opposing gameplan **difficulty** (rand(33/66/99)) is greater than opposing gameplan **experience_as**(100 - rand(33/66/99) > 100)
* increases **accuracy** 

## predict - defense
* occurs when **experience_against** - opposing gameplan **difficulty** (rand(33/66/99)) is greater than opposing gameplan **experience_as**(100 - rand(33/66/99) > 100)
* increases **reflex**

## dodged - defense
* occurs when evasion score > accuracy
* temporary - reset after initiation resolved
* negates all damage to defender

## blocked - defense
* occurs when reflex > speed
* reduces damage taken 
* temporary - reset after initaition resolved
* allows for counter attack if not **gassed**

# Gameplan

## initiation frequency
* influences **initiation score**
* low(r33), medium(r66), high(r99)

## base_cardio
* **cardio** paid when entering movement stage
* low(r33), medium(r66), high(r99)

## initiation_cardio
* **cardio** paid when initiating
* low(r33), medium(r66), high(r99)

## difficulty
* low(r33), medium(r66), high(r99)
* compete against experience as/against to determine **fumble** and **predict** status

## optimal range
* influences **movement**
* **distance** - **optimal range** influences **initiation score** 

## skill bonuses 
* bonuses increase value of named **skills**.

# Skills
##Reflex
* Serves as base for reflex score

##Strength
* base for power score

##Recovery
* speed of recovery while gassed
* modifies cardio recovery between rounds
* modifies consciousness recovery between rounds

##Chin
* modifies fraction of damage to consciousness

##Endurance
* determines max / starting cardio

##Heart
* determines chance to quit against **dazed** **gassed** and **pinned**

##Accuracy
* base for accuracy score

##Fortitude

##Grappling
* improves positioning recovery when in close range
* increases positioning damage when in close range
* increases positioning defense when in close range
* reduces opponents positioning recovery when in close range
* increases bloodied damage when in close range

##Pocket
* improves positioning recovery when in medium range
* increases positioning damage when in medium range
* increases positioning defense when in medium range
* reduces opponents positioning recovery when in medium range
* increases bloodied damage when in medium range

##Striking
* improves positioning recovery when at long range
* increases positioning damage when at long range
* increases positioning defense when at long range
* reduces opponents positioning recovery when at long range
* increases bloodied damage when in long range

##Evasion
* base for evasion score

##Speed 
* base for speed score
* base for power score

#Techniques

##newTechIntro - follow this when adding a new technique
* add to $scope.techAnimations
* techniques with modifiers add to $scope.modifiers and INIT inside initializeFight() and off side @resetTempCombatMods
* add INIT to $scope.initializeTechniques()
* Add to @checkPostDamageTech() or @checkDuringInitTechniques() as appropriate (add skipAbility clause if it can be modified with "Flying") + may turn on animation here
* add to $scope.checkList and $scope.checklistItems as appropriate
* Add to @doTechChecks() (see if the SHIELD BASH clause exists)
* create @resolveTech() if/where approriate + may turn on animation here
* add animation art to img2


##INIT
* Animation Indexes in $scope.techAnimations and initiated in $scope.animations with .value=false in @initializeFight
* Animations ended inside @end Animation
* techniques with modifiers added to $scope.modifiers and tracked with $scope.corner[side][modifier]
$scope.corner[side][modifier] and $scope.animations[side][animation] initiated in respective on functions (see specific technique)
* Active techniques .id .name .exp get placed into $scope.activeTechniques[side][slot] inside @initializeCornerStrategy
* initiated corner[side][tech.name] as false inside @initializeTechniques 
* Monitoring of tech modifiers status done in @getModifierValue

##Blood Lust
* Activates inside @checkPostDamageTech() when dealing sufficient bloodied damage and passing @conditionCheck
* Deactivates when initiating and target dodges inside @resolveInitiation or target fully blocks inside @evaluateBlock or initiation does insufficient bloodied damage inside @checkBloodlust or fails @conditionCheck
* Adds 1.5x to strength inside @getPowerScore()

##Blood Rage 
* Activates inside @checkPostDamangeTech() when accepting sufficient bloodied damage and passing @conditionCheck
* Deactivates after 15 cycles inside unless renewed
* Adds 1.5x to cardio regen inside @regenCardio(between rounds) and @stallForCardio(inside round)

##Unstoppable Frenzy 
* Activates inside @checkPostDamageTech() when major bloodied damage taken while under Blood Lust or dealing major bloodied damage while under Blood Rage
* Prevents consciousness damage inside @dealDamage and quit inside @checkQuit
* Deactivates after 20 cycles inside resetTechniques() and sets vitals[side].cardio = 0

##Flying
* Activates inside @checkDuringInitTechniques() as first function when passing @conditionCheck and @techRangeCheck
* Enters "flying" and travels far -> medium -> close range until technique found in @findFlyAbility.
* increases power score and entertainment value of that technique
* skips that technique when finishing checkDuringInitTechniques()  

##Shield Smash
* Activates inside @checkDuringInitTechniques() which turns on corner[side].shield_smash 
* @resolveShieldSmash called in @resolveInitiation which applies cardioDMG + cardio cost when target blocks 
* corner[side].shield_smash turned off in @resetTechniques
* does cardio damage based on power score (can be modified by Flying)

##Jumping Strike
* Activates inside @checkDuringInitTechniques() which turns on corner[side].jumping_strike and animations[side][jumping_strike].value
* corner[side].jumping_strike turned off if initiation dodged and @resetTechniques
* turns on corner[side].stunned otherwise
* corner[side].stunned turns off inside resetTempCombatMods
* Can be modified by flying

##Maul 
* Activates inside @checkDuringInitTechniques() turning on corner[side].maul and animations[side].maul.value
* corner[side].maul turned off if dodged and @resetTechniques
* increase Power by 1.3 and increase chance to quit by 15%. 

##Burning Strike
* Activates inside @checkDuringInitTechniques() turning on corner[side].burning_strike and animation[side].burning_strike.value
* corner[side].burning_strike turned off if dodged or fully blocked or inside @resetTechniques
* converts a portion of bloodied damage to consciousness damage and deals burning damage
* can be modified by flying

## Suffications
* activates inside @checkDuringInitTechniques()
* turned off if dodged or @resetTechniques
* Deals  cardio damage to pinned opponent inside @resolveSuffication
* damage increased by poison - checklist[side][poison]

## Venom spit
* activates inside @checkDuringInitTechniques()
* turned off if dodged or fully blocked or @resetTechniques
* adds to checklist[target].poison inside @resolveVenomSpit if any bloodied damage done

## Cobra Strike
* activates inside @checkDuringInitTechniques()
* turned off if dodged or fully blocked or @resetTechniques
* goes to close range even if blocked or dodged inside of @checkTechCobraStrike
* pins opponent and turns on opponents corner[side].poison_catalyst which turns off in @resetTempCombatMods when opponent not pinned
* .poison_catalyst increases poison damage 3x

## Memorizing Gaze 
* activates inside @checkDuringInitTechniques() and runs out in 15 cycles in @resetTechniques
* prevents target from moving and lowers their evasion. 

## Prayer of Fortitude
* activates inside @noInitTechniques
* heals consciousness if timer.noInit > 2. 

## Turtle
* activates inside @checkDuringInitTechniques()
* increases reflex while gassed