<div align="center">

<img src="./.github/icon.svg" alt="" width="72" height="72">

<h1>Akış</h1>

<p>
  <a href="https://github.com/uzaylikafasi/akis-surumler/releases/latest">Download</a>
  ·
  <a href="./CHANGELOG.md">Changelog</a>
</p>

[![Release](https://img.shields.io/github/v/release/uzaylikafasi/akis-surumler?style=flat-square&label=release)](https://github.com/uzaylikafasi/akis-surumler/releases/latest)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Downloads](https://img.shields.io/github/downloads/uzaylikafasi/akis-surumler/total?style=flat-square&label=downloads)

### A clean, ad-free YouTube Music player for Android

Phones and tablets, one app. Synced lyrics, a real queue, an equalizer and your library, without the clutter.

</div>

<div align="center">
  <table>
    <tr>
      <td colspan="3"><img alt="Now playing on a tablet" src="./.github/screenshots/tablet-2-now-playing.png"></td>
    </tr>
    <tr>
      <td width="33%"><img alt="Now playing" src="./.github/screenshots/phone-7-now-playing.png"></td>
      <td width="33%"><img alt="Synced lyrics" src="./.github/screenshots/phone-10-lyrics.png"></td>
      <td width="33%"><img alt="Album page" src="./.github/screenshots/phone-4-album.png"></td>
    </tr>
  </table>
</div>

## Features

- **Everything on YouTube Music**: search with suggestions and filters, albums, artists, playlists, moods and genres.
- **Synced lyrics** with line-by-line follow, karaoke highlight, timing offset and translation.
- **A queue that behaves**: drag to reorder, swipe to remove, play next, endless radio when the queue runs out.
- **Your library**: sign in to bring your liked songs, playlists, albums and followed artists; or use it without an account and keep everything on the device.
- **Sound**: 10-band equalizer with presets, bass and treble, loudness normalization, skip silence, volume boost with a limiter.
- **Listening stats** from your own history, kept on the device.
- **Downloads** for offline listening inside the app.
- **Scrobbling** to Last.fm and ListenBrainz, with offline plays sent later.
- **SponsorBlock** to skip non-music parts.
- **Tablet layout** with a sidebar, side-by-side lyrics and queue, and a fullscreen player.
- **Notification controls** with like and mute buttons; Android Auto support.
- **Automatic updates** from this page.
- Adaptive colors taken from the cover art, dark and light themes.

## Install

1. Download the latest `akis-x.y.z.apk` from [Releases](https://github.com/uzaylikafasi/akis-surumler/releases/latest).
2. Open it and allow installing from this source when Android asks.
3. Akış checks this page for new versions and offers to update itself (Settings › About).

> [!NOTE]
> Akış is an independent project and is not affiliated with YouTube or Google.

## Built with

| Part | Used |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Lucide icons, Inter |
| Playback | AndroidX Media3 (ExoPlayer, MediaSession) |
| YouTube Music | InnerTubeX |
| Storage | Room, DataStore |
| Network and images | OkHttp, Ktor, Coil |
| Lyrics | YouTube Music, LRCLIB |

## Feedback

Found a bug or want a feature? [Open an issue](https://github.com/uzaylikafasi/akis-surumler/issues).
