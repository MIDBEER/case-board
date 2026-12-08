<p align="center">
  <img src="docs/images/banner.png" alt="Case Board - a shared investigation board for Discord voice channels" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/html5-e34f26-3f0368.svg" alt="HTML5" />
  <img src="docs/images/badges/javascript-f7df1e-9c3bed.svg" alt="JavaScript" />
  <img src="docs/images/badges/firebase-realtime-database-dd2c00-4466a2.svg" alt="Firebase Realtime Database" />
  <img src="docs/images/badges/discord-activity-5865f2-7168ff.svg" alt="Discord Activity" />
  <img src="docs/images/badges/build-none-single-file-2b3137-8cd57f.svg" alt="No build step, single file" />
</p>

Case Board is a detective-style investigation board for groups. Players pin people, places, events, evidence and photos to a dark corkboard, connect them with typed relationships, and let the board rank suspects with a score that explains every point. It runs in any browser and also as a Discord Activity inside a voice channel, where everyone in the channel edits the same board in real time through Firebase Realtime Database. The interface is in Thai, and the sample case shown here is fictional.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/board.png" alt="The board with the fictional sample case: people, evidence, events and places connected by red and grey wires" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/analysis.png" alt="Analysis panel: suspect ranking with a five-axis radar chart and the list of links behind each point" /></td>
    <td width="50%"><img src="docs/images/timeline.png" alt="Timeline drawer that orders every dated card along the case" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/library.png" alt="Case library with a mini map of each board and open or closed filters" /></td>
    <td width="50%"><img src="docs/images/closed.png" alt="Closing a case: verdict stamp, chosen culprit and the score at close" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots show the built-in fictional sample case.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Board | Pan and zoom canvas with six card types (person, place, event, evidence, detail, photo); add cards from the tool rail, number keys or a double click; fit to screen; touch pan and pinch zoom on phones |
| Links | 14 relationship types (evidence, access, motive, alibi, contact and more) in three strengths; colour shows whether a link raises suspicion, is neutral, or clears someone |
| Dossier | Edit a card's title, description, date and time, notes, `#tags`, key-value details and attached photos; paste images or drag them onto a card; photo lightbox |
| Analysis | Ranks every person on five dimensions (means, opportunity, motive, proximity, anomaly) from the links on the board, draws a radar chart, and lists the exact link behind each point; a verified alibi lowers the score |
| Timeline | Drawer that places every dated card in order and jumps to the card on click |
| Search | Filter cards by name, notes or `#tag` |
| History | Undo and redo for every edit |
| Case library | Several cases per browser, each with a mini map preview, open and closed filters, and totals |
| Close a case | Pick a verdict (solved, referred, unsolved, cold) and a culprit, write a conclusion, play a stamp animation, and lock the board until it is reopened |
| Storage | Cases and images are kept in the browser; export one case or back up all cases to a file, and import them again |
| Real-time sharing | Share a room code; edits, presence and photo thumbnails sync between tabs on one machine and across machines through Firebase |
| Discord Activity | Detects when it is opened inside Discord, routes database traffic through Discord's proxy, and gives each voice channel its own shared board |

## Highlights

- **Built around Discord's sandbox.** Inside a Discord Activity every request to another domain is blocked unless it goes through Discord's proxy. The app is one self-contained HTML file: the favicon is embedded, web fonts load only outside Discord, and the Activity handshake is done directly over `postMessage` instead of loading Discord's SDK from a CDN. When it detects Discord it sends all database calls through the proxy path.
- **One operation log for everything.** Every edit is recorded as a small operation. The same operation is applied locally, saved, added to the undo stack and broadcast. Edits from other players arrive as operations too, so local editing, tab-to-tab sync and cloud sync share one code path, and in a shared room undo only reverts your own changes.
- **Firebase without the SDK.** Sync uses the Realtime Database REST API: writes are plain HTTP requests and live updates stream through Server-Sent Events. A new player loads the room's starting snapshot and then replays the operations. Photos travel as small thumbnails on a separate path, which keeps the operation log light and stops one player's undo from deleting a picture others are looking at.
- **Stable rooms in Discord.** The shared board is tied to the server and voice channel rather than to Discord's per-launch instance ID, so closing and reopening the Activity returns to the same board. Boards created by an older version are moved over once, automatically.
- **Explainable scoring.** Suspect scores come from the relationship types and strengths on the board, measured against the case's central event. Every point in the analysis panel names the link that produced it, the tier labels describe how densely a person is connected rather than claiming guilt, and verified alibis are kept out of the connection paths.
- **Smooth on large boards and phones.** Cards and links are indexed for constant-time lookup, dragging a card redraws only its own wires, layout reads are avoided inside the drag loop, and expensive visual layers are reduced on touch devices.
- **Careful with data.** Older saved data is migrated into the case library, unreadable data is kept aside instead of being overwritten, and the app warns when the same case is open and being edited in another tab.
- **Keyboard friendly.** Shortcuts for adding cards, linking, fitting, searching, the timeline and undo, visible focus styles, and arrow-key navigation in menus.

## Tech stack

- **App:** a single HTML file with plain HTML, CSS and JavaScript; no framework, no build step, no third-party libraries
- **Browser storage:** IndexedDB for cases and images, `localStorage` for small settings
- **Sync:** Firebase Realtime Database over REST and Server-Sent Events; BroadcastChannel between tabs
- **Platform:** Discord Embedded App (Activity)
- **Rendering:** DOM cards with an SVG layer for the wires

## Architecture

```mermaid
flowchart LR
    UI["Board UI<br/>cards, wires, panels"] --> OPS["Operation log<br/>apply, undo, broadcast"]
    OPS --> IDB[("IndexedDB<br/>cases, images")]
    OPS --> BC["BroadcastChannel<br/>other tabs"]
    OPS -- "REST + event stream" --> FB[("Firebase RTDB<br/>room snapshot, operations,<br/>presence, thumbnails")]
    DC["Discord voice channel<br/>Activity frame"] -- "Discord proxy" --> FB
    DC --> UI
    OPS --> SC["Scoring engine"]
    SC --> UI
```

Main parts of the app:

- **Board and rendering:** view transform, card and wire rendering, mouse, touch and keyboard input
- **Operation log:** creates, applies and inverts operations for undo and redo, and hands them to the sync layer
- **Scoring engine:** graph distances from the case's central event and per-dimension scores with their sources
- **Panels:** dossier editor, analysis panel, timeline, modals and help
- **Case library:** list, filter, create, close and lock cases, import and export
- **Sync layer:** BroadcastChannel for tabs, Firebase REST and event stream for rooms, presence and image thumbnails
- **Discord bridge:** detects the Activity frame, performs the handshake and maps the voice channel to a room

## Notes

The sample case and every name in it are fictional.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
