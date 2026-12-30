# VibeFlix

**Films, series, live TV and sport in one free Roku player.**

Say I’m halfway through *Dune* when the football kicks off. I want to watch the match, then carry on with the film at full-time without once changing apps.

So I built a player for my Roku Streaming Stick+. I vibe-coded the whole thing with AI in a few days, which is where the name **VibeFlix** came from.

[![VibeFlix opens on Tonight’s picks, with Spider-Man, The Rings of Power and Harry Potter](opening.webp)](clips/home.mp4?raw=true)

[Home clip · 10s](clips/home.mp4?raw=true) · [Home screenshot](screens/home.jpg) · [Full tour · 90s](#take-the-90-second-tour)

## On my Roku

### Finding something to watch

I started with films and series. In the Search clip, it takes just two letters to find *Dune*. On nights when I haven’t decided what to watch, I can browse new releases, play a trailer or see which HBO Max series have a new episode.

| Search | Movies | TV Shows |
| :--- | :--- | :--- |
| [![Searching for Dune with the on-screen keyboard](screens/search.jpg)](screens/search.jpg) | [![The Further Mis-Adventures of Cliff Booth, Ray Gunn and Dune](screens/movies.jpg)](screens/movies.jpg) | [![It’s Florida, Man, Harry Potter and My Favorite Murder in the HBO Max row](screens/tv-shows.jpg)](screens/tv-shows.jpg) |
| [Search clip · 10s](clips/search.mp4?raw=true) | [Movies clip · 10s](clips/movies.mp4?raw=true) | [TV Shows clip · 10s](clips/tv-shows.mp4?raw=true) |

### Switching to the match

I added live TV next, starting with BBC One, ITV1 and CNBC UK. The guide grew to include news, entertainment, documentaries on Discovery Channel and financial coverage from CNBC and Bloomberg TV.

Sport got its own guide with **17 UK channels** across Sky Sports, TNT Sports and Premier Sports. At kick-off, I go straight to Live Sports in the sidebar. In either guide, pressing Replay takes me back to the last channel I watched.

| Live TV | Live Sports |
| :--- | :--- |
| [![BBC One, Casablanca on BBC Two and This Morning on ITV1](screens/live-tv.jpg)](screens/live-tv.jpg) | [![Live Test Cricket on Sky Sports Main Event with the World Darts Championship up next](screens/live-sports.jpg)](screens/live-sports.jpg) |
| [Live TV clip · 10s](clips/live-tv.mp4?raw=true) | [Live Sports clip · 10s](clips/live-sports.mp4?raw=true) |

### Picking up where I left off

The last piece was making it easy to come back. **Watchlist** keeps the films and series I’ve saved for later. **Continue Watching** remembers where I stopped, right down to the episode and playback position.

| Continue Watching | Watchlist | Settings |
| :--- | :--- | :--- |
| [![Resume a film or episode at a saved position](screens/continue-watching.jpg)](screens/continue-watching.jpg) | [![Eight saved films and series on the first Watchlist page](screens/watchlist.jpg)](screens/watchlist.jpg) | [![Playback preferences and the Watchlist settings category](screens/settings.jpg)](screens/settings.jpg) |
| [Continue Watching clip · 10s](clips/continue-watching.mp4?raw=true) | [Watchlist clip · 10s](clips/watchlist.mp4?raw=true) | [Settings clip · 10s](clips/settings.mp4?raw=true) |

So at full-time, I open **Continue Watching**, select *Dune* and press **Resume**. I’m back in the scene I left before kick-off.

## Take the 90-second tour

[Download the gallery ZIP](https://github.com/matthewbradbury98-source/VibeFlix/archive/refs/heads/main.zip), unzip it and open `index.html`. Select **Play all** to see all nine sections in sidebar order.

The tour combines Roku screenshots with recreated navigation. I hid personal details on Home and Settings and used sample data for Search, Watchlist and Continue Watching. The listings reflect what was on screen at the time.

## Building and testing on Roku

I built VibeFlix with **BrightScript** and **Roku SceneGraph**. Testing on my own stick caught a bug I’d missed. I saw “Saved to Watchlist”, closed the app and reopened it to find the title missing.

I changed the app to read the list back before confirming a save. When I repeated the test, the title was still there. [Read the build notes](BUILD.md) for the architecture, release history and test results.

This is a showcase of my personal build. VibeFlix charges no fee, though some programmes require a provider subscription. The installer, source code and stream configuration are private.
