# MusicMover

Copy your liked songs and playlists from one Spotify account to another, right in your browser.

**Open it: https://brickey8171.github.io/MusicMover/**

![The page with two accounts connected](docs/screenshot.png)

## What it does

- Copies your liked songs, plus playlists with their names, descriptions, song order and public or private setting.
- Only ever reads the old account. Nothing is removed from it.
- Can be stopped and started again. It adds only the songs that are still missing.
- Saves other people's playlists as the original, or makes your own copy.
- Runs entirely in the browser. There is no server, and logins are kept only in the open tab.

## Who can use it

Spotify limits small apps like this one to a few accounts, each added by hand. If yours isn't on the list, the page tells you, and you can use your own Client ID instead:

1. Open the [Spotify developer dashboard](https://developer.spotify.com/dashboard) with an account that has Premium and create an app.
2. Set the Redirect URI to `https://brickey8171.github.io/MusicMover/`.
3. Under User Management, add the name and email of your other Spotify account.
4. On the page, open "Use my own Client ID" and paste it in.

The page never needs a client secret. Don't share yours.

## What isn't copied

Local files, playlist folders, custom playlist covers, the dates songs were added, and who can edit shared playlists.

Spotify also limits how many requests an app can make. If you hit that limit, wait and press "Copy selected" again to continue.

## Hosting your own copy

Everything is in `index.html`, with nothing to build. Put it on any https address. The built-in Client ID only works at the address above, so your copy will ask for its own.

## Licence and credits

The code is under the [MIT licence](LICENSE).

Fonts: [Righteous](https://fonts.google.com/specimen/Righteous) and [Figtree](https://fonts.google.com/specimen/Figtree), under the SIL Open Font License (see `licenses`).

MusicMover is not made by or connected to Spotify.
