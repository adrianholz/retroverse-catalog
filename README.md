# retroverse-catalog

The public game catalogue of [Retroverse](https://github.com/adrianholz), a free emulation frontend. It says which game a file is: title, system, year and maker, with a permanent ID for each game.

It holds **no games, no pictures and no text from other sites**. Only facts.

## What's here

| Path | What it is |
|---|---|
| `data/systems.json` | The systems: names, file extensions, folder names and numbers on other sites |
| `data/games/` | One small file per game, in folders by the first letters of its title |
| `data/ids.json` | The highest IDs ever given out |

A game file looks like this:

```json
{
  "id": "RVG-0004098",
  "title": "F-Zero",
  "year": 1990,
  "releases": [
    {
      "id": "RVR-0004098",
      "system": "snes",
      "versions": [
        { "name": "F-Zero (USA)", "hash": "…", "source": "libretro-database" }
      ]
    }
  ]
}
```

- **An ID never changes and is never used again.** When two entries turn out to be one game, the one that stays lists the other under `merged`.
- **`hash`** is the file's fingerprint as RetroAchievements computes it. Disc games have a serial number instead.

## Releases

Retroverse checks once a week for a new release. Each one is a small database, a list of checksums and a signature. Retroverse only installs a release that carries the project's signature.

## Corrections

Open an issue with the game's ID, what is wrong and where the right fact can be checked. Please don't copy titles, descriptions or lists from sites that don't allow it.

## Licence

[CC BY-SA 4.0](LICENSE). Sources are named in [ATTRIBUTION.md](ATTRIBUTION.md).
