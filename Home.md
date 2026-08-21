<a href="https://chromewebstore.google.com/detail/mifkoaojgmldfkkkhfdofgjakfhdmaim">
  <img width="206" height="58" alt="Disponible sur le Chrome Web Store" src="https://github.com/user-attachments/assets/cb67c61f-8b05-4130-ba16-ce1e0bc7e3d5" />
</a>

OGame Multiverse is a browser extension designed for players managing multiple OGame accounts or universes simultaneously. It centralizes the tracking of your game sessions in a side panel of the browser to help you better manage your inactivity time on each universe.

> [!NOTE]
> This extension is tolerated since version 1.2.0.0 => [related topic on OGame Origin](https://forum.origin.ogame.gameforge.com/forum/thread/535-ogame-multiverse/?postID=1535#post1535).


<img width="1050" height="366" alt="image" src="https://github.com/user-attachments/assets/6ab1311c-b57a-4746-8836-67e4fdd87a83" />

## Multi-Universe Monitoring & Inactivity Tracking
The extension automatically detects and lists all OGame universes opened in your browser since it was activated. You get an immediate overview of your ongoing game instances.

For each universe:
- View the time elapsed since the last interaction (refresh or navigation) on the corresponding tab. This feature allows you to quickly identify tabs that require your attention.
- Set a custom alert threshold (in minutes). The extension visually notifies you as soon as no interaction has been detected on the tab since that delay.
- A button allows you to directly open the corresponding tab and refresh it simultaneously.

> [!NOTE]
> Opening the tab and refreshing it are manual actions, equivalent to a standard browser refresh. There is no automation in this process.

## Event Monitoring
Display the content of your Event Box directly in the extension. Each indicator is customizable and can be disabled according to your preferences:
- Distinct tracking of your own, friendly, and hostile fleets.
- Display of the number of unread messages.
- Display of the number of unread chat messages.

> [!WARNING]
> The accuracy of this monitoring depends on two factors:
> - Browser management: When a tab is inactive, modern browsers may suspend or "freeze" background processes to save memory, which may interrupt data updates.
> - Session status: If your game session has expired (disconnection by the OGame server), the extension will no longer be able to retrieve the latest information from your Event Box.

> [!NOTE]
> Event monitoring is only displayed when an OGame universe tab is active.
>
> If this is not the case, then only the inactivity reminder is available:
>
> <img width="347" height="282" alt="image" src="https://github.com/user-attachments/assets/4c4f0c9a-2fe4-4717-8830-9477826494c5" />



