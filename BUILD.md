# Building VibeFlix for Roku

[Back to the tour](README.md)

**Version 10.13.2 · Roku Streaming Stick+ · BrightScript and SceneGraph**

I used AI to help write and test the app over a few days. Trying each version with the remote shaped the design. One change came from watching the logo jump as Home loaded. Another came from losing a saved film after closing the app.

## From the remote to the screen

```mermaid
flowchart TD
    R[Roku remote] --> S[SceneGraph interface]
    S --> C[Home, Search, Movies and TV Shows]
    S --> L[Live TV and Live Sports]
    S --> P[Watchlist, Continue Watching and Settings]
    C <--> T[Catalogue tasks and cache]
    L <--> G[Guide and schedule tasks]
    C --> V[Native Roku video player]
    L --> V
    V -->|Playback progress| P
    P <--> M[Profile storage task]
    M <--> D[Roku registry and recovery copies]
    M -. Optional Watchlist backup .-> B[Paired Mac]
```

### Opening the app

The first version of the transition moved the large logo towards its position on Home while background work was starting. On the stick it looked jumpy. The wordmark now fades where it is. Home already has its own small logo in place. The animation runs for 4.28 seconds and can be skipped. Secondary catalogue updates wait until after the opening.

### Keeping a saved title

A save message once appeared even though the title was missing after a restart. I changed what counts as a successful edit. The app reads back the saved titles and compares them with the intended list and its revision.

```mermaid
sequenceDiagram
    participant UI as Watchlist
    participant Task as Profile task
    participant Store as Roku storage
    UI->>Task: Send the edited list and revision
    Task->>Store: Save the profile and recovery copies
    Task->>Store: Read back the latest valid copy
    Store-->>Task: Saved titles and revision
    alt Both match
        Task-->>UI: Confirm the save
    else The check fails
        Task-->>UI: Report the write problem
    end
```

The registry holds the profile and a separate Watchlist copy. A temporary device cache gives the app another place to recover from. On reopening, the app compares valid revisions. A paired Mac can also back up saved titles. Pressing Replay within eight seconds undoes an accidental removal.

### Watching live

The TV guide and sports guide share the same layout. Up and Down move between channels, Left and Right change categories, and Replay returns to the last channel. The UK sports list contains 17 entries. Some channels appear in both guides. There are **46 distinct configured channels** across the two lists. This count describes the catalogue. It doesn’t guarantee playback, picture quality or provider access.

## What changed

| Version | Milestone |
| --- | --- |
| 10.4 | BBC One, ITV1 and CNBC UK joined the film and series interface. |
| 10.7–10.8 | The UK sports guide grew to 17 entries. Live TV adopted the same navigation and layout. |
| 10.9 | Discovery and National Geographic joined the guide as the project became VibeFlix. |
| 10.11–10.12 | Continue Watching, a cinematic opening, extra Watchlist protection and six Settings categories. |
| 10.13–10.13.2 | Eight square tiles per page, a centred opening fade and a fix for returning from page two. |

## What I checked

| Test | Result |
| --- | --- |
| Local regression suite | 1,685 checks passed for 10.13.2, including 161 remote-input checks. |
| Watchlist on the stick | A saved title returned after reopening. The 14-title list displayed eight on page one and six on page two. |
| Paging on the stick | From the first tile on page two, Left returned to page one with the eighth tile selected. |
| Continue Watching | Resume worked during on-device testing. |
| Live TV | The screenshot shows the guide on the stick. Live sources were tested in earlier builds. There was no new full channel scan for 10.13.2. |

## Gallery credits

The Movies, TV Shows, Live TV and Live Sports images show the Roku interface and the listings at capture time. The Home image omits the greeting, saved status and playback position. The profile and version line in Settings is hidden. Search, Watchlist and Continue Watching demonstrate the interface with artwork from the captured rows, a sample nine-title list and illustrative playback progress.

The clips add highlights and remote cues to demonstrate the interface. The intro follows the timing of the 10.13.2 animation. Programme artwork and channel marks belong to their respective owners. The original sports guide includes a [cricket photograph from Unsplash](https://unsplash.com/photos/a-close-up-of-a-cricket-ball-on-some-grass-KJGxUPBtFss).

