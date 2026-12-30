# first blood 🩸

My first [Blood](https://blood-lang.org/) project. I decided to learn it like I do any new language: by generating images and building a **Wave Function Collapse** (WFC).

<img src="images/island.png" width="512" alt="A generated pixel map: a long green island with dark forests and sandy beaches, surrounded by blue sea">

Nobody drew this island. The program only knows which tiles may sit next to each other, and the coastline comes out of that.

## How it works

There are five tiles, from low to high: deep sea, water, sand, grass and forest. Neighbours may be at most one step apart, so water never touches grass.

1. Every square starts out as "could be any tile".
2. Pick a square and choose one of its options.
3. Cross out everything around it that no longer fits, and keep going outwards.
4. Move on to the undecided square with the fewest options left, until the map is done.

The rule is also a promise in the code. `make_map` can't return a map that breaks it:

```blood
ensures { map => all_fit(map, grid.across()) }
```

## Run it

You need Blood. I used version 0.0.28 on an Apple Silicon Mac. Blood is still early pre-alpha, so newer versions may break this code.

```sh
cd wfc
blood run
```

This saves the map as `picture.png` and opens it. Every run makes a new one. The programs open the picture with the macOS `open` command, so that part won't work on other systems.

To run the tests:

```sh
blood test
```

**Things to play with** in `wfc/main.blood`: the colours, `Tile.weight` (how common each tile is) and `block` (the size of a square in pixels).

## The folders

They're in the order I made them, and each one is its own small Blood project.

| Folder | What it does |
|---|---|
| [`hello`](hello) | First steps: the syntax, written as tests |
| [`art`](art) | Random colours that turn into stripes |
| [`blocks`](blocks) | A grid of randomly coloured squares |
| [`tiles`](tiles) | Grass, sand and water, with rules for who can be neighbours |
| [`wfc`](wfc) | The Wave Function Collapse map generator |

| `art` | `tiles` |
|---|---|
| <img src="images/stripes.png" width="256" alt="Horizontal stripes in green, yellow, turquoise and grey"> | <img src="images/tiles.png" width="256" alt="A map of small grass, sand and water squares"> |

## License

[MIT](LICENSE)
