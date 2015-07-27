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

## bloodied TODO
* adds injuries at intervals.
* one of bloodied nose, bloodied vision, bruised leg, bruised torso at interval 1
* taking more damage at interval 1 may add more injuries
* interval 2 upgrade interval 1 injury -> broken nose, broken orbital bone, fractured leg, broken rib.
* interval 3 upgrade -> mask of blood, broken leg, ruptured organ, 
* interval 4 upgrade -> death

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