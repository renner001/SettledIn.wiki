New room types are added on top of the existing base game room types. Having more of these new room types will lead to a higher settlement score which in turn causes buffs.

## How should the scoring be generated?
### Is having more room of the same type beneficial?
Pro: Will make building the settlement deliver positive feedback even longer, e.g. once all rooms are there, we build more of them

Con: There is no clear "maximum score" anymore, since it could scale indefinitely
Con: Building 20 bedrooms will count as well as 2-3 unique rooms.

### Should the room score count as well?
There is a in-built scoring system in Rimworld. A workshop with score 300 is way bigger and fleshed out than a score of 30. 
Decision: Yes. The room will only count starting at a certain threshold score, e.g. 100 for museums. That way, only rooms with x minimum buildings will count reliably. The best room score will be shown in the settlement tab

### Room benefits
Global buffs would be bad. It needs to be limited to the buildings inside the room or the pawns on this map. Exception: Special global buildings, like a "bureau of defense", etc.
Possible boosts:
* mood boost on the map (low effort and performance impact)
* more efficient recipes? should be limited to personalized production buildings, since else a "toggling effect" would make it unusable
* global bonus
* per building bonuses? e.g. faster production -> requires a building comp that gets its bonus set during the roomroleworker update?

* settlement score bonus can be global...

## Buffs based on Settlement score

### More traders 
CON: 
**Either more money or more often? Buffing both is exponential...
**Since Hospitality etc. mods and storytellers already influence this stat massively, rather going with more money per trader?
PRO:
** requested a lot since own mods just for that exist and are often subsribed in conjunction.
Decision: Yes.

### Traders have more money

maybe by updating that xml section, maybe change StockGenerator_SingleDef for Silver with a harmony Patch..

`

  <TraderKindDef>
    <defName>Orbital_BulkGoods</defName>
    <label>bulk goods trader</label>
    <orbital>true</orbital>
    <stockGenerators>
      
      <!-- Resources -->
      <li Class="StockGenerator_SingleDef">
        <thingDef>Silver</thingDef>
        <countRange>2000~4000</countRange>
      </li>
`

No. Just increasing the silver will not work for colonies requiring goods. Alternatively we will increase all stocks throught the GetRandom() method patch.



### More quests: 

Yes, since once a colony is fully fledged out, entertaining the player requires activities like questing. 


### Not accepted

* Mood buff _->no, since there is already a ideology trait giving mood buffs for builder ideoligions_
* Raid sizes _-> no, since raids already scale with wealth and this mod should go in conjunction with the endtimes mod series that actually tries to get rid of raids_

## Calculation of Settlement Score

Room_Wealth ranges between
0 badshit poor
2500 average medium sized rooms
to infinity and beyond...

Room_Space ranges between
12x12 rooms standard rooms around 78
5x3 bedroom around 16
large workshops around 300

Room_Imressiveness ranges between
48 -> decent
80 -> somewhat imressive
102 -> very impressive

total score is the sum of all room scores

`
totalScore = Sum(room_1..room_n)
`

each room score consists of
* the role score of the type of this room
* wealth / impressiveness -> would improve rooms that have arts, nice flooring, ... . Yes!
* cleanliness of room? -> ugly rooms are worth less... _-> no, would require constant recalculations_

`
roomScore(room) = f(roomRoleScore(role(room)), 
`

the role scores calculate as
* sum of the values(building) of all role specific buildings. values are assigned constantly?