# VibeFlix

**Films, series, live sport and TV in one free Roku app.**

[![VibeFlix opens on a row of films and TV shows. View the Home demo.](opening.webp)](clips/home.mp4?raw=true)

I called it **VibeFlix** because I vibe-coded the whole app with AI in just a few days.

I wanted to find a new cinema release, binge a new series or switch to the match without changing apps. Now I can do all three with one Roku remote. The TV guide covers news, entertainment and documentaries on Discovery Channel, with CNBC and Bloomberg TV for the markets.

VibeFlix itself is free to use. This is my personal Roku build. Programme availability depends on the provider and some content requires a subscription.

## Take the 90-second tour

[Download the gallery](https://github.com/matthewbradbury98-source/VibeFlix/archive/refs/heads/main.zip), unzip it and open **index.html** to play all nine clips in order. You can also select any preview below for its ten-second MP4.

| | | |
| :---: | :---: | :---: |
| [![Watch the VibeFlix opening, then move through Trending Now.](screens/home.jpg)](clips/home.mp4?raw=true)<br>**Home**<br>[10s clip](clips/home.mp4?raw=true) · [Demo still](screens/home.jpg) | [![Type two letters with the remote to narrow the results to one film.](screens/search.jpg)](clips/search.mp4?raw=true)<br>**Search**<br>[10s clip](clips/search.mp4?raw=true) · [Demo still](screens/search.jpg) | [![Browse new releases and save a film for later.](screens/movies.jpg)](clips/movies.mp4?raw=true)<br>**Movies**<br>[10s clip](clips/movies.mp4?raw=true) · [Demo still](screens/movies.jpg) |
| [![Move through a row of series and see the synopsis change with each selection.](screens/tv-shows.jpg)](clips/tv-shows.mp4?raw=true)<br>**TV Shows**<br>[10s clip](clips/tv-shows.mp4?raw=true) · [Demo still](screens/tv-shows.jpg) | [![Jump to page two, then press Left to return to the eighth title on page one.](screens/watchlist.jpg)](clips/watchlist.mp4?raw=true)<br>**Watchlist**<br>[10s clip](clips/watchlist.mp4?raw=true) · [Demo still](screens/watchlist.jpg) | [![Check how much time is left and choose Resume.](screens/continue-watching.jpg)](clips/continue-watching.mp4?raw=true)<br>**Continue Watching**<br>[10s clip](clips/continue-watching.mp4?raw=true) · [Demo still](screens/continue-watching.jpg) |
| [![Go from the markets to documentaries and add Discovery to Favourites.](screens/live-tv.jpg)](clips/live-tv.mp4?raw=true)<br>**Live TV**<br>[10s clip](clips/live-tv.mp4?raw=true) · [Roku screenshot](screens/live-tv.jpg) | [![Browse football, Formula 1, cricket and tennis in the UK channel guide.](screens/live-sports.jpg)](clips/live-sports.mp4?raw=true)<br>**Live Sports**<br>[10s clip](clips/live-sports.mp4?raw=true) · [Demo still](screens/live-sports.jpg) | [![Find opening volume, Home screen options and Watchlist backups.](screens/settings.jpg)](clips/settings.mp4?raw=true)<br>**Settings**<br>[10s clip](clips/settings.mp4?raw=true) · [Roku screenshot](screens/settings.jpg) |

I captured the **Live TV** and **Settings** screenshots directly on my Roku Streaming Stick+. I hid the profile and version line in Settings. The other stills and all nine silent clips recreate the 10.13.2 interface using sample titles, schedules and remote-button cues. The opening uses the app’s animation timing.

## The button that got me stuck

I had 14 titles in my Watchlist. Eight fitted on the first page and six on the second. Fast Forward got me to page two, but when I pressed Left on its first tile I couldn’t get back.

I changed the way the grid handles that edge. Left now lands on the eighth tile of page one. I tested it on the same stick with the same remote. You can see the return trip about five seconds into the [Watchlist demo](clips/watchlist.mp4?raw=true).

## Under the hood

I built the app in **BrightScript** using **Roku SceneGraph**. The remote drives nine sections. The player records where I stop, the Watchlist checks its saved copy, and the live guides share the same controls.

[Explore the architecture, release history and tests](BUILD.md)

This repository contains the showcase. The app source, installer, stream configuration and personal viewing data stay private.

