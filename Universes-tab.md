The **Universes** tab lists all the OGame universes opened in your browser and gives you an immediate overview of your active game instances. It is also where the settings of each universe are found, including those of the [[Events tab](https://claude.ai/chat/Events-Tab)](Events-Tab).

## Universe Dashboard
* **Flexible Layout:** Display universes in either a list or grid format, dynamically adapting to the side panel width.
* **Categorized & Reorderable:** Organize universes into two distinct sections (**Favorites** and **Other Universes**), with full support for drag-and-drop reordering within each group.
* **Global Alert:** A red exclamation mark appears next to the **Universes** tab title as soon as one or more universes have exceeded their inactivity threshold, whichever tab is currently displayed.

**Per-Universe Controls:**
* **Inactivity Tracking:** Monitor elapsed time since the last interaction (refresh or navigation) to instantly spot tabs needing attention.
* **Custom Alert Thresholds:** Set an inactivity limit (in minutes) to trigger visual alerts when a tab exceeds the delay.
* **One-Click Refresh:** Click <img width="40" height="40" alt="image" src="https://github.com/user-attachments/assets/540c8feb-4933-4e05-9e8a-2836801f1099" /> to instantly focus and refresh the corresponding tab.

<img width="711" height="1004" alt="Side Panel Details" src="https://github.com/user-attachments/assets/505a0c49-54c3-4f4d-a8c9-00e40eeec283" />

### Last Observed Indicators
Displays status from your last viewed Event Box directly within the extension. Each indicator can be individually customized or toggled:
* **Fleet Tracking:** Monitor own, friendly, and hostile fleet movements separately.
* **Unread Messages:** View counts for unread system messages.
* **Chat Notifications:** Track unread chat messages.
* **Fleet Slots:** Number of active fleets out of your maximum number of fleet slots.
* **Expedition Slots:** Number of active expeditions out of your maximum number of expedition slots, computed from your player class, your Astrophysics level and your lifeform bonuses.

Like every indicator, these counters reflect the state as seen by the player the last time the universe was viewed.

## Tab Management
* A **green bar** highlights the active OGame tab in the current window.
* <img width="20" height="21" alt="image" src="https://github.com/user-attachments/assets/35112242-43e4-4d09-b719-2e2dc9856019" /> **Universe open in current window:** Hovering reveals <img width="22" height="17" alt="image" src="https://github.com/user-attachments/assets/152330c3-3dc1-48bf-9470-84b7bb95429e" />, allowing you to switch to that tab with a single click.
* <img width="23" height="19" alt="image" src="https://github.com/user-attachments/assets/e37ecfe2-a586-4eff-8110-729812eda662" /> **Universe open in another window:** Hovering provides quick actions:
  * **Open only in another window:** Displays <img width="17" height="18" alt="image" src="https://github.com/user-attachments/assets/71573ca5-992d-45f0-a251-37a926b715e0" /> to move the tab to your current window in one click.
  * **Also open in current window:** Displays <img width="16" height="14" alt="image" src="https://github.com/user-attachments/assets/c93863cf-5c4a-4205-85c9-ecfece5cd837" /> to close duplicate tabs in other windows with a single click.
* <img width="19" height="20" alt="image" src="https://github.com/user-attachments/assets/4b6cbbba-68a9-4409-ba49-d8e8b67eb010" /> **Universe not open:** Indicates that the universe is not open in any browser window.

## Universe Settings
Click the gear button of a universe to open its settings. They are organized in collapsible groups, collapsed by default to save space:

* **Alert threshold:** The inactivity delay (in minutes) after which the universe is flagged as needing a refresh.
* **Last observed indicators:** Show or hide each indicator of the universe (hostile, friendly and own fleets, messages, chat, fleet slots, expedition slots).
* **Events tracking:** Enable or disable fleet event tracking for the universe. When it is enabled, a matrix lets you choose which fleets are displayed in the Events tab: see [[Fleet Event Filters](https://claude.ai/chat/Events-Tab#fleet-event-filters)](Events-Tab#fleet-event-filters).
* **Delete universe data:** Removes the universe and its data from the extension. To avoid accidents, the button asks for a confirmation: after the first click, it is briefly locked, then you can either confirm or cancel (with the **Cancel** button, or by clicking elsewhere).

## See also
* [[Events Tab](https://github.com/ogame-multiverse/ogame-multiverse-extension/wiki/Universes-tab)](Events-Tab): fleet events, filters and ghost fleets.