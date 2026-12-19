# 🎧 Top 5 — Rotation

Five artists, five tracks each. This is my personal rotation, with 25 hand-picked songs you can open in Spotify.

## 💿 What’s in rotation

| Rank | Artist | Start with |
| :---: | --- | --- |
| 01 | Yeat | [Nun id change](https://open.spotify.com/track/00zk0uua6s2ifh0Nc3ppfW) |
| 02 | Kendrick Lamar | [Barbed Wire](https://open.spotify.com/track/7M2cKcvCnflzp9WcxGjlbm) |
| 03 | Steve Lacy | [Dark Red](https://open.spotify.com/track/3EaJDYHA0KnX88JvDhL9oa) |
| 04 | PinkPantheress | [Nineteen](https://open.spotify.com/track/5XmI1062gtk39XjFMRye0K) |
| 05 | Mac Miller | [Objects in the Mirror](https://open.spotify.com/track/4zlfuYV39hjCa5RbgdhVCr) |

## ✨ Explore the chart

- **Expand an artist** to reveal their five tracks. Each row has its own accent colour, portrait and oversized rank.
- **Pick a song** to see its title and artist before opening Spotify. Choose the app or browser, or cancel to stay in the chart.
- **Share an artist** by copying the page URL with a row open. A link ending in `#kendrick`, for example, opens Kendrick Lamar’s tracks.

## ⌨️ Keyboard controls

| Key | Action |
| --- | --- |
| ↑ / ↓ | Open the previous or next artist |
| Tab / Shift + Tab | Move between controls |
| Enter | Activate the focused control |
| Escape | Dismiss the dialog or collapse the open artist |

Cancel gets focus first when the dialog opens. The page also respects your device’s reduced-motion preference.

## 🚀 Run locally

```sh
git clone https://github.com/beekay12/Top-5-Artists.git
cd Top-5-Artists
```

Open `index.html` in a browser. No build step, package install or Spotify API key is required.

## 🛠️ Built with

- **HTML, CSS and vanilla JavaScript** for the responsive accordion and native confirmation dialog.
- **[GSAP](https://gsap.com/) 3.13.0** for the staggered entrance, row transitions and dialog animations.
- **WebP portraits** and **Fraunces**, **Public Sans** and **IBM Plex Mono** for the type.

The portraits and GSAP load locally. Google Fonts and Spotify use the network.

## 🎛️ Make it yours

Edit the artist rows in `index.html`. Each `.track-link` points to a Spotify recording. Replace its URL with `https://open.spotify.com/track/TRACK_ID` and update the title and duration by hand. The app link is built from the same track ID.

To change the palette, edit the `--accent` value for each artist’s `data-artist` selector.

## 📄 Licence

The original project code is available under the [MIT Licence](https://opensource.org/license/mit). GSAP, fonts and artist images remain subject to their respective licences and rights.
