<h2 align=center> NO ONE CARES! THIS MINE NOW! </h2>

i copyed this so i could use my html files but there was no templates so i made/stole this one! copy if you want.

[![](https://data.jsdelivr.com/v1/package/gh/interloper-mym/PhaazeUnblockedGames/badge)](https://www.jsdelivr.com/package/gh/interloper-mym/PhaazeUnblockedGames)

i used ai to make the readme and scrape photos and my games for the games.json

---

<h1 align="center">Phaaze Games</h1>

<p align="center">
  A big pile of browser games on one page. No installs, just click and play.<br><br>
  <b><a href="https://interloper-mym.github.io/PhaazeUnblockedGames/">▶ Play now</a></b>
  &nbsp;·&nbsp;
  <a href="https://discord.gg/gnndNWXZtC">Discord</a>
</p>

<p align="center">
  <a href="https://interloper-mym.github.io/PhaazeUnblockedGames/"><img src="photos/hexic.png" width="360" alt="Hexic HD title screen"></a><br>
  <i>Newest game: Hexic HD</i>
</p>

## What's on here

- **Games:** Hexic HD, Hollow Knight, Half Life, Cookie Clicker, ClusterTruck, Geometry Dash Web, MeatBoy, Super Monkey Ball 1 & 2 and more
- **Retro:** Klonoa Empire of Dreams, Wipeout 64
- **Tools:** EmulatorJS, Ruffle Player, Data URL Generator and more

The full list is in [`games.json`](games.json).

## Using the site

- Press `/` to jump to the search box.
- Use the buttons at the top to show one category.
- An open game has buttons for fullscreen, a new tab and download.
- Some games load their files from other sites, so a downloaded copy may still need internet.

## Adding a game

1. Put the game's `.html` file in `games/`.
2. Put a picture in `photos/`. 4:3 looks best, like 600 x 450.
3. Add an entry at the **end** of `games.json`, so the newest game is at the bottom:

```json
{
  "name": "My Game",
  "image": "photos/mygame.png",
  "path": "games/mygame.html",
  "new": true,
  "category": "game"
}
```

- Put a comma after the entry before it, but not after the last one.
- Capital letters count. `meatboy.html` and `Meatboy.html` are different files.
- `"new": true` shows the NEW badge. Take it out when the game isn't new anymore.
- The categories are `game`, `retro` and `proxy/tool`. A new name makes a new button.

The site updates a minute or two after you save.

## Making your own copy

1. Fork this repo.
2. In `index.html`, change `GITHUB_USER` and `GITHUB_REPO` to yours. If you skip this, your copy keeps loading this site's games.
3. Change `SITE_NAME` and `SITE_TAGLINE` in the same file.
4. Go to **Settings > Pages** and publish from the `main` branch.

## What's in the repo

| Path | What it is |
| --- | --- |
| `index.html` | The whole site |
| `games.json` | The list of games and tools |
| `games/` | Game pages |
| `tools-pr0xys-etc/` | Tool pages |
| `photos/` | Card pictures |
| `assets/` | Extra sounds and images |

## Credits

- Made by **mym** ([interloper-mym](https://github.com/interloper-mym)), with **enderstorm** and **cash**. Everyone else is under **Credits** on the site.
- Started from the Native games site template by Parcoil Network.
- Games belong to the people who made them.
- Hexic HD has its own repo: [Hexic-hd-web](https://github.com/interloper-mym/Hexic-hd-web).
