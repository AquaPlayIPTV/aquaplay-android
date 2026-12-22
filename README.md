# AquaPlay IPTV for Android TV and Fire TV

An IPTV player made for the TV remote: live TV, the TV guide, catch-up, films and series from your own playlist.

![Live TV with the guide beside it](screenshots/01-live-tv-and-guide.jpg)

**On Android TV with Google Play:** [get AquaPlay on Google Play](https://play.google.com/store/apps/details?id=com.aquaplay.tv). Updates come by themselves.

**On a Fire TV Stick, or a box without Google Play:** install it with the Downloader app (below), with the code **1167505**. It is always the newest version, from this link:

```
https://github.com/AquaPlayIPTV/aquaplay-android/releases/latest/download/AquaPlay.apk
```

This repository holds the releases of the Android app. AquaPlay's source code is not published.

AquaPlay is a player only and comes with no channels or content: you need a playlist from your own provider.

## Install on a Fire TV Stick

1. **Get Downloader**: on the Fire TV, search for *Downloader* and install it (it is free, by AFTVnews).
2. **Allow it to install apps**: *Settings → My Fire TV → Developer options → Install unknown apps*, and switch Downloader on. If there are no *Developer options*, open *Settings → My Fire TV → About*, press OK on your device's name seven times, and go back.
3. **Download AquaPlay**: open Downloader, type **1167505** into its address box and choose *Go*. (The link above works too.)
4. **Install** when asked, then **Open**. Downloader offers to delete the downloaded file afterwards; you can.

## Updating

From version 1.0.55 this copy updates itself: it asks GitHub for the newest release each time it opens, downloads it and checks it; on Android 12 and later it installs it by itself in the background, on older Android and Fire TV it asks Install now or Later; your playlists and settings stay. To update an older copy, do the same again: the code 1167505 always gives the newest version. It installs over the old one and keeps your playlists and settings. (From Google Play, updates are automatic.)

## What it does

- M3U playlists, Xtream Codes accounts and MAG (Stalker) portals; set up from your phone by scanning a code on the TV; an Xtream account can have a guide (EPG) address of its own
- Live TV with groups, favourites and recently watched, the schedule beside the list or a guide grid, reminders and search across channels and programmes
- Categories in the TV Catalogue (films, sport, news and more) and programme pictures (Premium), where your guide has them
- Reload a playlist on its own, or together with its guide; a catch-up type for each playlist
- The date your playlist expires, and on to the next channel by itself when one fails
- Random channel, a group in the main menu, and country codes hidden in names
- Touch on phones and tablets: tap, drag and long press
- Hide channels with no guide (Premium), and press Left or Right on the list to change group (settings)
- CH+ and CH- can page the channel list a page at a time, either way round
- Stream quality for each channel, and a channel's guide chosen by hand
- A number pad on the screen for remotes without digit keys, and a programme's episode number and title in the guide
- Catch-up where your provider has it: replay programmes, start one over, rewind live TV; when a programme ends, keep watching or go back
- A channel, film or episode that drops reconnects by itself, films and episodes from where they stopped
- Movies & Series: sort, hide watched, jump by letter, Continue watching and Recently watched, which you can clear, Skip intro and Up next, Simkl
- A page for each film, with its story, cast and director, and series in the same look with their cast and director and a row of episodes
- Films and series from addons you add, with the address sent from your phone; trailers play inside AquaPlay
- Captions (CC) on more live channels
- The right film when the details are wrong, addon sources in one list, and descriptions translated with your own Google Gemini key
- OK over a film or an episode shows the info bar first, with Pause ready; OK again pauses
- Movies & Series sorted as your provider sends them, newest added, A to Z, year or rating, with a Default sort of your own
- Subtitles in a panel beside the picture, found online (OpenSubtitles), with sync, size and colour; the remote's Subtitle and Audio buttons step through the tracks
- Four text sizes up to Extra large, and the guide's channel logos there from the moment the list opens
- A choice of player for films, series, catch-up and channels: Auto, ExoPlayer or Nova
- 25 languages, no advertisements, no tracking, no account

## Free and Premium

Everyday watching with one playlist is free and complete. Premium adds the extras, all together for one price: **$5 a month, $15 a year or $25 for good**, bought through Google Play, with a free 7-day trial there.

Premium includes: multi-view (up to four channels at once, from any of your playlists), recording with a full-screen Recordings page, more than one playlist with All favourites from all of them, and sending to another TV, your own channel groups, hiding channels with no guide, programme pictures, linked devices, backup channels, sorting and numbering favourites, New since last time, reminders before a playlist expires, choosing the User-Agent of a playlist, backup and restore, catch-up further back than the last day, the TV Catalogue beyond today and reminders, more than one guide read together, profiles, the parental PIN and locked channels, your own channel numbers and remote buttons, the sleep timer and delay warning, subtitles found online, more subtitle styles and subtitles from your phone, and the OLED and Custom themes. The full list is on the [Free and Premium page](https://dolev24.github.io/aquaplay-iptv/features.html).

**Installed with Downloader there is no free trial, and on a device without Google Play, such as a Fire TV Stick, Premium cannot be bought.** Everything else in AquaPlay is free.

| | |
|---|---|
| ![Your movies and series](screenshots/02-movies-and-series.jpg) | ![Add your playlist from your phone](screenshots/03-add-from-phone.jpg) |
| ![The full TV guide](screenshots/04-tv-guide.jpg) | ![Start over and rewind live TV](screenshots/05-start-over-and-rewind.jpg) |
| ![Continue where you stopped](screenshots/06-continue-watching.jpg) | ![Subtitles your way](screenshots/07-subtitle-style.jpg) |
| ![Make it yours: themes, accent colours, text size and layouts](screenshots/08-make-it-yours.jpg) | |

The pictures show made-up channels and films: AquaPlay plays what is in your own playlist.

## Questions, problems and ideas

Ask on our **[Discord](https://discord.gg/5A5mDrwK8w)**, report a bug with an [issue](https://github.com/AquaPlayIPTV/aquaplay-android/issues), or write to devdolev@gmail.com. The [privacy policy](https://aquaplayiptv.github.io/privacy.html) says what AquaPlay keeps and sends.

Follow **[@AquaPlayIPTV](https://x.com/AquaPlayIPTV)**

## Also on Samsung TVs

AquaPlay is free, with everything included, on Samsung Smart TVs: [aquaplay-samsung](https://github.com/AquaPlayIPTV/aquaplay-samsung).
