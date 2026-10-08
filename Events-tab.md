The **Events** tab lists the fleet events of all your universes, as seen by the player. Like the fleet counters of the [Universes tab](Universes-Tab), events reflect the state of the universe the last time it was viewed.

> **Fleet event tracking is disabled by default.** It is enabled per universe, in the *Events tracking* group of the [universe settings](Universes-Tab#universe-settings). The Events tab is only displayed while at least one universe has it enabled: it disappears when you disable the last one, and reappears as soon as you enable one. This applies to every open side panel; if you were on the Events tab when it disappears, the side panel switches back to the Universes tab.

## Chronological Fleet List
* Events from all universes are grouped by universe and sorted by arrival time.
* Each universe section has a header with its tab management badges and its reload button.
* The cards of the universe active in the current window are highlighted.
<img width="649" height="760" alt="OgameMultiverse-Events-Compact" src="https://github.com/user-attachments/assets/2693f281-abf8-42cb-88e7-ee85f8dac5fc" />


## Optional Timeline
Check **Show timeline** to display a timeline with markers every 15 minutes, linked by a rail:
* A date badge appears when the day changes.
* When many empty time slots follow one another, only the first and the last are displayed, linked by a dotted line.

<img width="646" height="1199" alt="OgameMultiverse-Events-Timeline" src="https://github.com/user-attachments/assets/fe8530c8-9bd2-4f64-a459-825f52ee8cf6" />


## Real-Time Countdowns
* Countdowns update every second, using the formats `Xd XXh`, `Xh XXm` or `Xm XXs`.
* Once the arrival time has passed, the card switches to a "finished" state.
* A tooltip shows the exact arrival time.

<img width="588" height="255" alt="Ogame" src="https://github.com/user-attachments/assets/a8690ebe-a509-419d-9aa8-94583520d3f2" />


## Fleet Ownership
Each fleet is flagged as **own**, **hostile** or **friendly**. Some missions are considered friendly even when the fleet is not yours: transport, ACS defend, exploration and anomaly reward delivery. Returning fleets and [ghost fleets](#ghost-fleet-detection) have their own style.

## Automatic Grouping
Consecutive fleets are merged into a single group when they share the same mission, the same return status, the same ownership (own or not), the same ghost status, and arrival times at most 5 minutes apart. Hovering a group shows the details of its sub-cards, each with its own countdown.

<img width="331" height="62" alt="image" src="https://github.com/user-attachments/assets/48bb3a92-9729-428f-bc83-871b2a378304" />



## Fleet Event Filters
Filters let you choose, for each universe, which fleets are displayed in the Events tab. **They are configured from the [Universes tab](Universes-Tab#universe-settings)**, in the *Events tracking* group of the universe settings: the matrix is displayed below the *Enable fleets tracking* option, and only while that option is enabled.

<img width="344" height="536" alt="image" src="https://github.com/user-attachments/assets/86e4210e-115f-4c55-8a6f-9c7445891628" />

* Attack and ACS attack share a single row, as do anomaly encounter and ACS anomaly encounter.
* **Ghost:** when checked, ghost fleets are always displayed, whatever the filters of their mission type. When unchecked, they follow the regular filters. This lets you hide your espionage fleets while still seeing the ones flagged as ghost.
* **Check all** and **Uncheck all** buttons set every box at once.
* Every box is checked by default. Filters only hide events in the Events tab: they apply to outbound and return trips, and do not affect the indicators of the Universes tab.

## Ghost Fleet Detection
Ghost fleets are detected by their mission type and composition. Only your own fleets can be flagged as ghost.
* **Espionage:** the fleet is not made up solely of espionage probes and travels between one of your moons and position 16 of a system (outbound from the moon, or returning to it). 

* **Harvest:** the fleet is not made up solely of recyclers and is attached to a moon (origin on the outbound trip, destination on the return trip). 
* **Colonisation:** the fleet is not made up solely of colony ships and is attached to a moon (origin on the outbound trip, destination on the return trip). 

* **Deployment:** return trip only, from one of your own moons, carrying at least one resource. 

<img width="336" height="142" alt="image" src="https://github.com/user-attachments/assets/6c92a198-ba4f-4f0a-ac41-7566a6c73fef" />
<img width="332" height="121" alt="image" src="https://github.com/user-attachments/assets/cef4cd02-8ac0-4aaa-a641-888a7d0c44d7" />
<img width="335" height="121" alt="image" src="https://github.com/user-attachments/assets/4eb398b9-e8d8-4a4c-9cfc-7995319ccef1" />
<img width="333" height="63" alt="image" src="https://github.com/user-attachments/assets/2a7d9c14-1652-4deb-b2e7-f42986bde71c" />


## See also
* [Universes Tab](Universes-Tab): dashboard, indicators, tab management and universe settings.
