Monuments are things that can be placed around the settlement to improve the settlement score but have no immediate function.

# Small Monument
Small Monuments are special art that improves the settlement score if set-up. 

It derives from normal art:

`
<ThingDef ParentName="BuildingBase" Name="SculptureBase" Abstract="True">
    <thingClass>Building_Art</thingClass>
    <altitudeLayer>Building</altitudeLayer>
    <passability>PassThroughOnly</passability>
    <pathCost>50</pathCost>
    <useHitPoints>true</useHitPoints>
    <minifiedDef>MinifiedThing</minifiedDef>
    <thingCategories>
      <li>BuildingsArt</li>
`


Monuments cost extremely much and can only built in the monument atelier? _should be added in a later mod version, e.g. with incomplete art pictured during construction...

### Small Monument of Wealth
Costs lots of silver

### Small Monument of Industrial Labor
Costs lots of production time and components

### Small ...

# Large Monuments
Large Monuments are buildings that are constructed in place. Share the load -> multiple people can work on the same thing.

### Large Monument of the Industrial Age
Requires the Industry research level.

### Large ...