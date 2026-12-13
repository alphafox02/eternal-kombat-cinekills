# Eternal Kombat: Cinekills

Thirteen short movies for [Eternal Kombat](https://github.com/alphafox02/eternal-kombat), a free,
non-commercial fan project built on the Sega CD game *Eternal Champions: Challenge from the Dark Side*.
In that game each fighter has a Cinekill, a short full-motion-video finisher. These are new versions of
those movies.

![Stills from the thirteen Cinekills](previews.png)

*Frames from the movies as the Sega CD plays them (256×208 in the console's colours), shown at twice
the size.*

- **Finished videos, sound left out.** Each file is a complete Sega CD movie in the game's own format,
  with only its sound track left blank. Eternal Kombat's build writes the movie onto the disc it makes
  from the player's own copy of the game and copies that copy's original sound into it. No audio, code
  or art from the game is stored here.
- **AI-generated.** Every frame was made with AI video and image models, run locally. Each movie follows
  the timing and staging of the original Cinekill so that it fits the game's sound.
- **Not official.** A fan project, not made, approved, endorsed or sponsored by Sega or by the owners of
  *Eternal Champions* or *Mortal Kombat*. The characters, their names and their designs belong to their
  owners, and no rights to them are claimed. The people shown are not meant to look like, or be, any real
  person.
- **Free.** Nothing here is sold or may be sold.

If you hold rights in anything here and want it changed or removed, please open an issue and it will be
taken down promptly.

## The files

| file | fighter | replaces |
|---|---|---|
| `slash.zk` | Slash | ZK.1 |
| `ramses.zk` | Ramses III | ZK.2 |
| `trident.zk` | Trident | ZK.3 |
| `riptide.zk` | Riptide | ZK.4 |
| `xavier.zk` | Xavier Pendragon | ZK.5 |
| `raven.zk` | Raven Gindhar | ZK.6 |
| `dawson.zk` | Dawson McShane | ZK.7 |
| `jetta.zk` | Jetta Maxx | ZK.8 |
| `larcen.zk` | Larcen Tyler | ZK.9 |
| `shadow.zk` | Shadow Yamoto | ZK.10 |
| `midknight.zk` | Midknight | ZK.11 |
| `blade.zk` | Jonathan Blade | ZK.12 |
| `rax.zk` | R.A.X. Coswell | ZK.13 |

Each has as many frames as the movie it replaces and is no larger, so the disc keeps its layout.

## Using them

Nothing to do here: Eternal Kombat includes this repository as `data/cinekills`, and its build uses it.

    git clone --recurse-submodules https://github.com/alphafox02/eternal-kombat

Cloned without it, the build keeps the game's original movies.
