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

## Embarrass 
* activates inside @checkDuringInitTechniques()
* increases opponents chance to quit by 5%.

## Overwhelm
* activates inside @checkDuringInitTechniques()
* stops reduces defenders evasion and reflex to 0.

## Brilliant Aura
* activates inside @checkDuringInitTechniques()
* makes opponent blinded - reduced accuracy and reflex

## Evasive Strikes
* activates inside @checkDuringInitTechniques()
* resolves inside @resolveEvasiveStrikes
* prevents opponent from countering

## Taunt
* activates inside @checkAnyTimeTechniques()
* adds 1.5x initIncrease inside @initiation of opponent

## Advancing Wall
* activates inside @checkDuringInittechniques()
* does facing damage and enters close range

## Fient
* activates inside @checkPreInitTechniques()
* when active and successful enters @resolveInitiation early

## Divine Intervention
* activates inside @checkAnyTimeTechniques() after doing 10 holy techniques
* restores all vitals to full