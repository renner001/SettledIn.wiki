### What is the goal of this mod:
* Bring a endgame motivation to keep on constructing new room, etc. 
* Connect it to the end times mod series by bringing in mood effects

### How dshould the mod feel?
Initial trials with the V1 scoring system showed that a "behind the scenes" mod that does not activly captivate the user is too subtle to be pleasant. Oportunities to give a "high", like when upgradign the settlement to a higher level and ulock new options are missed.

Therefore:
The mod should take a more captivatign role. Playthroughs that include this mod should actively feel different to other playthroughs.
* Advancing in settlement levels should be a active decision
* Unique challenges should come up with advancement that keeps the players attention somewhat focus on the settlement aspect of the game.

### What do I do during early to mid game that involves building and why?
* I need new construction buildings, because I reached a new game phase, e.g. fabrication bench
* I need new rooms to satisfy a colonist or personal astatic need
* New linkables change the layout of the base
* refactoring existing rooms? Distances, ...

### What does a large settlement lead to in game progression we could tap into?
* More Wealth -> larger raids
* More stuff that is produced -> larger trade volumes required, which is not today covered by the base game. Mods are currently used for that. replace that? A large settlement should lead to bigger trade caravans
* More beautiful rooms contain a lot of stuff, but the player is not incentivised 
  -> many objects in a room lead to a buff
  -> problem with that is it leads to temporary buffs like beautiful surroundings. More incentive is a long term buff like "ate in an impressive dining hall"
  -> small long term buff for every passing through of a certain room type, like "we have so beautiful {museums}" +2?
  -> 
* Constant building and rebuilding: 
 -> "We expanded much in the last quadrum"? Each build tick improves mood for a day
 -> "We make room for new things"? Each Deconstruct tick improves mood for a day
* More luxury -> more, better bedrooms, etc. -> (less agitated pawns,)  ?
* More space occupied -> Give tools to reduce the size of the settlement?
    * Feature Idea: Small Rooms Acceptance -> The more room we have, the smaller they may be before becoming "cramped" / real bonus on mood for small rooms
* Slower TPS -> ?
    * Mostly comes from too many tasks a pawn can potentially take up / finding the next task to perform.
    * Feature Idea: Pawn Specialization: Make it, that pawns want to specialize in single activities. Give a flat +12 mood boost and substract 2 for every assigned task?
    * Item degredation ticks take some performance
    * Feature Idea: Management Table to disable item degredation on that map.
* More stable colony -> more time to idle away -> crazy stuff that entertains the player? Mini-Game with benefits?
    * Feature Idea: Required Recreation schedule -> Pawns require more scheduled non-work time the higher the settlement level is?
* More people than different tasks
    * With many people, they start to be less unique. More people are doing the same tasks
    * Feature Idea: Map-wide Managers

### How to extend from there?
* Make more production buildings, e.g. by reserving one building to one pawn -> more rooms of the known kind will be built
* Make highly specialized production buildings, e.g. one per produce to increase the amount of rooms. To reach astatic goals, we could have specific linkables as well causing differently looking rooms
* NO new needs, as that would increase complexity during early game...
* New room types may be pleasing to the player, if the appropriate buildings are added, e.g. a museum. -> "cultural buildings"
    * museum
    * arts exhibit
    * monuments
    * Cartographer / starsight
    * Library
    * Trading Company
    * Surveillance Nexus
    * Communication Tower -> GalaxyFlix
    * Mining HQ, ... . Special buildings addressing a skill?
    * Shops -> Hospitality mod?
    * Gastronimie -> Gatronomie mod?
    * gardens
    * hygiene; bathroom / public bath / toilets -> dubs mods
    * psychologist -> psychology mod
    * throne room representative, e.g. town hall
    * courthouse
    * school -> children and learning mod
    * landing spots -> base game
    * garage / maintenance room
    * cinema
    * electrical / tech cabinets
    * Massage Clinic / Sauna
    * Greenhouse
    * Plant Nursery
    * Gym Room
    * Botanical Garden
    * Bureau of Disaster Resilience -> Bureaus for different purposes
        * Transportation
        * Public Health
        * Urban Planning
    * ...

### Categorization
* Specialized production buildings with unique linkables -> many possible with little effort creating multiple unique production rooms
* Decorative buildings that put alone in a room will form a room type that gives a boost, e.g. Museum, ...
* Reserving a building to a single pawn and alone in a room -> boost / leading to more of the same room type

### New mechanics required for this mod
* production buildings that use the WorkGiver_DoBills that have to be assigned to a single pawn
* extension to Room class that allows for a multitude of new room types. And a place to display the achieved rooms of the settlement
* buildings with a non-rectangular form and non-binary pathing validation?