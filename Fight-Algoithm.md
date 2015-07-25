# Vitals
## consciousness
* damage fraction increased by **vulnerability** of defender
* damage modified by **power score**
* regenerated **randomly** 
* fight stopped if <0
* round winner is one with more consciousness

## facing
* regenerated fully at round end
* damage fraction decreased by **vulnerability** of defender
* damage modified by **power score**
* creates **pinned** status when less than 0
* regen randomly within round

## cardio
* pay **idle cardio** in **movement** step 
* pay **initiation cardio** in **initiation** step
* regenerate at turn end randomly
* **gassed** status if cardio less than 0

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
* low vulnerability increases fraction of damage going to facing
* increased with **fumble** status
* increased with **gassed** status

# Statuses

## pinned
* occurs when facing < 0
* locks fighters **movement** and **initiation score** increase

## gassed
* occurs when **cardio** < 0
* reduces **reflex** and **evasion** score 
* locks fighters **initiation score** increase
* locks the ability for a fighter to counter

## fumble - offense
* occurs when gameplan **difficulty** (rand(33/66/99)) is greater than gameplan **experience_as**

## fumble - defense
* occurs when gameplan **difficulty** (rand(33/66/99)) is greater than gameplan **experience_as**
* increases **vulnerability**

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
* allows for counter attack if **blocked** status also active and not **gassed**

## blocked - defense
* occurs when reflex > speed
* reduces damage taken 
* temporary - reset after initaition resolved
* allows for counter attack if **dodged** status also active and not **gassed**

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
* does nothing

# Skills
##Reflex
##Strength 
##Recovery
##Chin
##Endurance
##Heart
##Accuracy
##Fortitude
##Grappling
##Pocket
##Striking
##Evasion
##Speed 
