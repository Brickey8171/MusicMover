![Music Mover: copy one Spotify account to another](docs/banner.png)

# Music Mover

Copy your liked songs and playlists from one Spotify account to another, right in your browser.

**Open it: https://brickey8171.github.io/MusicMover/**

![The page with two accounts connected](docs/screenshot.png)

## What it does

- Copies your liked songs, plus playlists with their names, descriptions, song order and public or private setting.
- Only ever reads the old account. Nothing is removed from it.
- Can be stopped and started again. It adds only the songs that are still missing.
- Saves other people's playlists as the original, or makes your own copy.
- Available in English and German.
- Runs entirely in the browser. There is no server, and logins are kept only in the open tab.

## One-time setup

Spotify wants everyone to use their own free app. The page walks you through it in about 5 minutes:

1. Open the [Spotify developer dashboard](https://developer.spotify.com/dashboard) with any account that has Premium: the old one, the new one or someone else's.
2. Create an app with the Redirect URI `https://brickey8171.github.io/MusicMover/`. Press Add next to it before saving.
3. Under User Management, add the name and email of your other Spotify account. If the app belongs to a third account, add both of yours.
4. Copy the Client ID and paste it into the page.

When you're done, you can remove the added accounts from User Management or delete the app. The copied music stays.

The page never needs the client secret. Don't share yours.

## What isn't copied

Local files, playlist folders, custom playlist covers, the dates songs were added, and who can edit shared playlists.

Spotify also limits how many requests an app can make. If you hit that limit, wait and press "Copy selected" again to continue.

## Hosting your own copy

The whole page is `index.html`, with nothing to build. The home screen icon also needs `manifest.webmanifest` and the `icons` folder. Put it on any https address. The setup shows the right Redirect URI for wherever you host it.

## Licence and credits

The code is under the [MIT licence](LICENSE).

Fonts: [Righteous](https://fonts.google.com/specimen/Righteous) and [Figtree](https://fonts.google.com/specimen/Figtree), under the SIL Open Font License (see `licenses`).

Music Mover is not made by or connected to Spotify.
