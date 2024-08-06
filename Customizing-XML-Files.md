# How to Customize Agencies (Jurisdiction, Vehicles, Peds, and Weapons)

## Agencies.xml
This file handles the general information about a list of agencies. Each agency has a list of peds, weapons, and vehicles. You can edit, remove, or add to this list. This is the "header" file that you can then map their jurisdiction to in the later sections using the ID or allow them to spawn anywhere on the map. Each agency in the list is wrapped in `<Agency> </Agency>` tags

### Agency
* FullName: Name that shows up on the UI
* ID: Used as initials and to tie this file to all other files that depend on it.
* Classification: Controls the type of agency and thier response, (Police,Sheriff,EMS,Security,etc.)
* PersonnelID: ID that ties to the DispatchablePeople.xml. Controls all ped spawning and variations.
* LessLethalWeaponsID: ID that ties to the IssuableWeapons.xml. Controls all possible less lethal options.
* SideArmsID: ID that ties to the IssuableWeapons.xml. Controls all possible sidearm options.
* LongGunsID: ID that ties to the IssuableWeapons.xml. Controls all possible long gun options.
* VehiclesID: ID that ties to the DispatchableVehicles.xml. Controls all possible vehicle spawning and variations

## DispatchablePeople.xml
This file handles the individual peds that make up the agency's personnel.
* ModelName: Model to spawn
* AmbientSpawnChance: Chance to spawn when the player is not wanted
* WantedSpawnChance: Chance to spawn when the player is wanted
* MinWantedLevelSpawn: Min wanted level this ped can spawn at (min of 0, use 0 for ambient spawns)
* MaxWantedLevelSpawn: Max wanted level this ped can spawn at (max of 10)

## IssuableWeapons.xml

### SideArms
This section makes up the weapons that the agency personnel will have on them at all times. Mod expectation is for pistols and pistol like weapons. You can add or remove any number of weapons that you like however the model needs to be spawnable and you must have at least one model to allow the personnel to do more than taser and melee. Each weapon in the list is wrapped in `<IssuableWeapon> </IssuableWeapon>` tags

### LongGuns
This section makes up the weapons that the agency personnel will have in their car and can use if the situation becomes drastic. Mod expectation is for shotguns and rifles. You can add or remove any number of weapons that you like however the model needs to be spawnable. Each weapon in the list is wrapped in `<IssuableWeapon> </IssuableWeapon>` tags

## DispatchableVehicles.xml

### Vehicles

* AmbientSpawnChance: Chance to spawn when the player is not wanted
* MaxOccupants: Max number of peds to be spawned with the vehicle (must be less than the number of seats)
* MaxWantedLevelSpawn: Max wanted level this vehicle can spawn at (max of 5)
* MinOccupants: Min number of peds to be spawned with the vehicle (can be 0 for empty vehicles)
* MinWantedLevelSpawn: Min wanted level this vehicle can spawn at (min of 0, use 0 for ambient spawns)
* ModelName: Model to spawn [List of Vanilla Models](https://wiki.gtanet.work/index.php?title=Vehicle_Models)
* RequiredLiveries: List of liveries that this vehicle must spawn with (if blank a random livery is chosen)
* RequiredPassengerModels: List of ped model names that MUST be spawned in this vehicle (will ignore other personnel settings)
* WantedSpawnChance: Chance to spawn when the player is wanted

## ZoneJurisdiction.xml
This file handles the jurisdiction at the zone level for the agencies listed above. Each entry represent a zone and an agency that can spawn there. You can have multiple agencies for each zone or none if you don't want any spawning there.

[GTA 5 Zone Map](https://www.igta5.com/images/gtav-map-neighborhoods.jpg) use in conjunction with Zones.xml to map the display name to the internal name

* AgencyInitials: ID from Agencies.xml
* ZoneInternalGameName: Internal zone name given by rockstar (to see all possible use Zones.xml)
* Priority: Agency with priority 0 for a zone with be considered the "Main Agency" in that zone (will show up on the UI next to the zone) increment by one for each agency spawn you add to the zone (ex LSSD-BC is the main agency in the Alamo Sea, however the LSSD agency can also spawn there)
* AmbientSpawnChance: Chance to use this agency the player is not wanted
* WantedSpawnChance: Chance to use this agency when the player is wanted
* CanSpawnPedestrianOfficers: Allows spawning police without cars (useful for metro areas, need to turn off for rural)

## CountyJurisdiction.xml
This file handles the jurisdiction at the county level for the agencies listed above. Each entry represent a county and an agency that can spawn there and is wrapped in `<CountyJurisdiction> </CountyJurisdiction>` tags. You can have multiple agencies for each county or none if you don't want any spawning there. County jurisdiction is one possible way that the dispatcher will decide to dispatch and is the fallback if there is no specific zone jurisdiction that can spawn. The intent of this section is to allow some agencies (like the air support divisions) to spawn in a large area without having to add it to each zone (100+).

* AgencyInitials: ID from Agencies.xml
* County: County created by me (to see all possible use Zones.xml)
* Priority: Agency with priority 0 for a zone with be considered the "Main Agency" in that zone (will show up on the UI next to the zone) increment by one for each agency spawn you add to the zone (ex LSSD-ASD is the main agency in both Blain and Los Santos County)
* AmbientSpawnChance: Chance to use this agency the player is not wanted
* WantedSpawnChance: Chance to use this agency when the player is wanted
* CanSpawnPedestrianOfficers: Allows spawning police without cars (useful for metro areas, need to turn off for rural)

## Zones.xml
This file handles the list of rockstar (and player) zones. It includes some general information in addition to the internal name (or coordinates). Each entry represent a zone.

* ZoneInternalGameName: Internal zone name given by rockstar
* DisplayName: Nice name to show in the UI
* ZoneCounty: County this zone is in (for county jurisdiction)
* IsRestrictedDuringWanted: If true, the player will get a 4 star wanted level for trespassing in the area
* State: State this zone is in (for license plates)

