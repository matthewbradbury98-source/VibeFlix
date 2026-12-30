# VibeFlix

**Films, series, live sport and TV in one free Roku app.**

[![VibeFlix opens to Tonight’s picks on Roku](opening.webp)](clips/home.mp4?raw=true)

I called it **VibeFlix** because I vibe-coded the whole app with AI in just a few days.

I wanted to find a new film, binge a series or switch to the match without changing apps. The TV guide also brings together news, entertainment and documentaries on Discovery Channel, with CNBC and Bloomberg TV for the markets.

## On my Roku

| Movies | TV Shows | Live Sports |
| :--- | :--- | :--- |
| [![Cliff Booth, Ray Gunn and Dune on the Movies screen](screens/movies.jpg)](screens/movies.jpg) | [![New episodes on HBO Max](screens/tv-shows.jpg)](screens/tv-shows.jpg) | [![Sky Sports Main Event showing Live Test Cricket](screens/live-sports.jpg)](screens/live-sports.jpg) |
| *The Further Mis-Adventures of Cliff Booth*, *Ray Gunn* and *Dune* | *It’s Florida, Man*, *Harry Potter* and *My Favorite Murder* | Live Test Cricket, the World Darts Championship and the Big Bash League |
| [Movies clip · 10s](clips/movies.mp4?raw=true) | [TV Shows clip · 10s](clips/tv-shows.mp4?raw=true) | [Live Sports clip · 10s](clips/live-sports.mp4?raw=true) |

These three screenshots came directly from my Roku Streaming Stick+. The sports guide has 17 UK channels across Sky Sports, TNT Sports and Premier Sports. Listings reflect the moment I took the screenshots.

VibeFlix itself is free to use. This is my personal Roku build. Availability depends on the provider and some programmes require a subscription.

## Take the 90-second tour

[Download the gallery](https://github.com/matthewbradbury98-source/VibeFlix/archive/refs/heads/main.zip), unzip it and open **index.html** to play all nine sections in sidebar order. You can also select any preview for its ten-second MP4.

| | | |
| :---: | :---: | :---: |
| **Home**<br>[![See the VibeFlix opening and tonight’s picks, including Spider-Man: Brand New Day and The Rings of Power.](screens/home.jpg)](clips/home.mp4?raw=true)<br>[10s clip](clips/home.mp4?raw=true) · [Edited capture](screens/home.jpg) | **Search**<br>[![Search for Dune with the on-screen keyboard.](screens/search.jpg)](clips/search.mp4?raw=true)<br>[10s clip](clips/search.mp4?raw=true) · [Demo still](screens/search.jpg) | **Live TV**<br>[![Find Casablanca on BBC Two, This Morning on ITV1 and Annie on Channel 4.](screens/live-tv.jpg)](clips/live-tv.mp4?raw=true)<br>[10s clip](clips/live-tv.mp4?raw=true) · [Roku screenshot](screens/live-tv.jpg) |
| **Watchlist**<br>[![Jump to page two, then press Left to return to the eighth title on page one.](screens/watchlist.jpg)](clips/watchlist.mp4?raw=true)<br>[10s clip](clips/watchlist.mp4?raw=true) · [Demo still](screens/watchlist.jpg) | **Continue Watching**<br>[![Compare a film and an episode with sample playback positions, then choose Resume.](screens/continue-watching.jpg)](clips/continue-watching.mp4?raw=true)<br>[10s clip](clips/continue-watching.mp4?raw=true) · [Demo still](screens/continue-watching.jpg) | **Settings**<br>[![Find opening volume, Home screen options and Watchlist backups.](screens/settings.jpg)](clips/settings.mp4?raw=true)<br>[10s clip](clips/settings.mp4?raw=true) · [Edited capture](screens/settings.jpg) |

I removed the personal greeting, progress and saved status from Home and hid the profile and version line in Settings. The Search, Watchlist and Continue Watching demos use artwork from the Roku screens with sample selections and progress. The videos use screen captures, highlights and recreated navigation. They show the interface without playing film or broadcast footage.

## The button that got me stuck

I had 14 titles in my Watchlist. Eight fitted on the first page and six on the second. Fast Forward got me to page two, but when I pressed Left on its first tile I couldn’t get back.

I changed the way the grid handles that edge. Left now lands on the eighth tile of page one. I tested it on the same stick with the same remote. You can see the return trip about five seconds into the [Watchlist demo](clips/watchlist.mp4?raw=true).

## Under the hood

I built the app in **BrightScript** using **Roku SceneGraph**. The remote drives nine sections. The player records where I stop, the Watchlist checks its saved copy, and the live guides share the same controls.

[Explore the architecture, release history and tests](BUILD.md)

This repository contains the showcase. The app source, installer, stream configuration and personal viewing data stay private.

