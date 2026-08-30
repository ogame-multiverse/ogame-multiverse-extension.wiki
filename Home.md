<a href="https://chromewebstore.google.com/detail/mifkoaojgmldfkkkhfdofgjakfhdmaim">
  <img width="206" height="58" alt="Disponible sur le Chrome Web Store" src="https://github.com/user-attachments/assets/cb67c61f-8b05-4130-ba16-ce1e0bc7e3d5" /></a>
<a href="https://addons.mozilla.org/addon/ogame-multiverse/">
  <img width="172" height="60" alt="Get the Add-on" src="https://github.com/user-attachments/assets/9f4a5bbc-e2bc-4a70-9861-acc7feadf935" /></a>

OGame Multiverse is a browser extension designed for players managing multiple OGame accounts or universes simultaneously. It centralizes session tracking in a dedicated side panel to help you monitor inactivity across all active universes.

Tolerated since version 1.2.0.0: [related topic on OGame Origin](https://forum.origin.ogame.gameforge.com/forum/thread/535-ogame-multiverse/?postID=1535#post1535).

<img width="938" height="371" alt="Extension Overview" src="https://github.com/user-attachments/assets/ff124722-1ae1-4fd0-a89f-712375d2c969" />

## Multi-Universe Monitoring & Inactivity Tracking
The extension automatically detects and lists all OGame universes opened in your browser, giving you an immediate overview of active game instances.

### Universe Dashboard
* **Flexible Layout:** Display universes in either a list or grid format, dynamically adapting to the side panel width.
* **Categorized & Reorderable:** Organize universes into two distinct sections (**Favorites** and **Other Universes**), with full support for drag-and-drop reordering within each group.

**Per-Universe Controls:**
* **Inactivity Tracking:** Monitor elapsed time since the last interaction (refresh or navigation) to instantly spot tabs needing attention.
* **Custom Alert Thresholds:** Set an inactivity limit (in minutes) to trigger visual alerts when a tab exceeds the delay.
* **One-Click Refresh:** Click <img width="40" height="40" alt="image" src="https://github.com/user-attachments/assets/540c8feb-4933-4e05-9e8a-2836801f1099" /> to instantly focus and refresh the corresponding tab.

<img width="711" height="1004" alt="Side Panel Details" src="https://github.com/user-attachments/assets/505a0c49-54c3-4f4d-a8c9-00e40eeec283" />

### Tab Management
* A **green bar** highlights the active OGame tab in the current window.
* <img width="20" height="21" alt="image" src="https://github.com/user-attachments/assets/35112242-43e4-4d09-b719-2e2dc9856019" /> **Universe open in current window:** Hovering reveals <img width="22" height="17" alt="image" src="https://github.com/user-attachments/assets/152330c3-3dc1-48bf-9470-84b7bb95429e" />, allowing you to switch to that tab with a single click.
* <img width="23" height="19" alt="image" src="https://github.com/user-attachments/assets/e37ecfe2-a586-4eff-8110-729812eda662" /> **Universe open in another window:** Hovering provides quick actions:
  * **Open only in another window:** Displays <img width="17" height="18" alt="image" src="https://github.com/user-attachments/assets/71573ca5-992d-45f0-a251-37a926b715e0" /> to move the tab to your current window in one click.
  * **Also open in current window:** Displays <img width="16" height="14" alt="image" src="https://github.com/user-attachments/assets/c93863cf-5c4a-4205-85c9-ecfece5cd837" /> to close duplicate tabs in other windows with a single click.
* <img width="19" height="20" alt="image" src="https://github.com/user-attachments/assets/4b6cbbba-68a9-4409-ba49-d8e8b67eb010" /> **Universe not open:** Indicates that the universe is not open in any browser window.

### Event Monitoring
Displays status from your last viewed Event Box directly within the extension. Each indicator can be individually customized or toggled:
* **Fleet Tracking:** Monitor own, friendly, and hostile fleet movements separately.
* **Unread Messages:** View counts for unread system messages.
* **Chat Notifications:** Track unread chat messages.