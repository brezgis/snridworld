<div align="center">

# snridworld

`_(@)"` This is a gridworld full of snails. It is a markov garden, drawn entirely in ascii, glyph by glyph on warm
dark earth, over soft washes of colour.

**Play it at [snail.brezgis.com](https://snail.brezgis.com).**

<img src="screenshots/demo.webp" alt="A cucumber being dropped into the ascii garden, and Gerald the snail crawling over to eat it" width="100%">

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

<img src="screenshots/beliefs.webp" alt="The value table and policy arrows of one snail, drawn over the garden" width="100%">

Press `v` to see what a snail believes about the garden.

</td>
<td width="50%" align="center" valign="top">

<img src="screenshots/hatching.webp" alt="An egg hatching into a small snail beside its parent" width="100%">

An egg hatches into a snaby.

</td>
</tr>
<tr>
<td colspan="2" align="center" valign="top">

<img src="screenshots/paper.webp" alt="The dark garden switching to a bright paper look" width="50%">

Press `d` for the old paper look.

</td>
</tr>
</table>

Everything in it is a little Markov process, including the tiles, the weather, the food, and the snails that live
there. The snails are **snagents** (snail agents). Some of them plan with value iteration, some learn by bumping into
things, and one of them is Dot, an honorary **snladybug** who just wanders.

## Who lives here

| who | brain |
| --- | --- |
| `_(@)"` Gerald, `_(e)"` Pea, `_(&)"` Mochi | **value iteration.** The planners: they know how crawling works and re-plan the whole garden 12 times a second, but only around food they have actually smelled. |
| `_(%)"` Fig | **Dyna-Q.** Learns from what happens to him, then daydreams 25 remembered moves after every step. |
| `_(8)"` Turnip | **plain Q-learning.** Learns only from the single step he just took. He gets there eventually. |
| `{:}o` Dot | **none.** A uniform random walk: a plain Markov chain over tiles. Her visit map converges to its stationary distribution. |

Each snagent has its own reward function. Dry soil hurts, lush moss is nice, lavender makes them sneeze, and food is a
goal. Crawling is stochastic, so pebbles get you stuck, leaf litter makes you veer, and puddles make you slide.

Press `v` to see what the selected snagent believes, as a classic gridworld value table with policy arrows. Learners
show `?` where they have never been.

## What goes on

- **The garden is a Markov chain.** Every tick, each tile rolls its dice on P(next type | type, weather, neighbours,
  elevation). Hover any square to see its actual transition probabilities.
- **The weather is a Markov chain too.** It moves between sun, cloud, rain and fog, and its transition matrix is
  shown in the corner.
- **Food has its own chain.** It goes from fresh to overripe to compost, which turns that square into lush moss.
  Bushes drop berries, and storms shake apples and cherries off the trees past the edge of the map.
- **Ripe food gives off a scent** that drifts about five squares. When two snagents race for the same cucumber, the
  winner says "mine!" and the other says "aw".
- **Days and nights cycle.** At night the snagents curl up and sleep, and fireflies come out.
- **After four meals a snail lays an egg.** The **snaby** that hatches inherits a fuzzy copy of its parent's brain and
  tastes, and a slightly shifted shell colour. Each snagent's card has a little ascii learning curve, so you can watch
  the learners improve.

## Controls

| do this | and this happens |
|---|---|
| drag, scroll, arrow keys | wander the garden |
| click a snagent (or a name) | select it, `Tab` cycles, `f` follows |
| `1`–`5`, or click a tool | pick up a tool (`1` cucumber, `2` strawberry, `3` lavender, `4` water, `5` moss). The same key, a second click, or `Esc` puts it away |
| click a `└ snabies` line | open or fold a parent's snabies in the list (they get their own row once grown) |
| click the ground | with a tool in hand, place it there. With empty hands, nothing happens (click a snail to meet it) |
| `[=] menu`, or the keys: | |
| `v` | beliefs: values, then policy arrows, then off |
| `w` | force a weather roll |
| `space` / `-` `+` | pause / speed |
| `n` | a new garden |
| `d` | the old paper look, or back to the dark garden |
| on a phone | drag pans · tap a snail to select it, or tap the ground to use the tool in hand · long-press a tile for its tooltip (odds, bush ripeness) · tap the title or the `snagents` chip to unfold the weather or the cast |
| `?seed=123` in the url | open a particular garden (the same seed always grows the same garden) |

## Run it

It is plain ES modules with no build step and no dependencies, so it only needs to be served over HTTP.

```sh
git clone https://github.com/brezgis/snridworld.git
cd snridworld
python3 -m http.server 8000
# open http://localhost:8000
```

```
index.html          the page, panels and styles
js/util.js          noise, palettes, small helpers
js/grid/world.js    the tile, weather and food chains; the island's shape
js/grid/brain.js    the crawling model (P), value iteration, Q-learning / Dyna-Q, the random walk
js/grid/textures.js how each terrain looks, one character at a time
js/grid/theme.js    the dark garden (default) and the paper look
js/grid/main.js     rendering, snagents, smell, snabies, day and night, input
```

It was spun out of snworld, a wall of ascii terrariums.

## Licence

The code is [MIT licensed](LICENSE).
