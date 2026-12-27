# Burnable Cobwebs (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Burnable Cobwebs in the game](./docs/cover.webp)
<!-- /pictures -->

Right click a cobweb with a fire source and it burns away. For Minecraft `26.4.1` with
[Marrow](https://marrowmc.com), written in Blood.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Raik176/burnable-cobwebs](https://github.com/Raik176/burnable-cobwebs) (commit `fed4a43`,
> version 0.2.2, MIT) by Right Hand Man. It is not made by, endorsed by, or affiliated with the
> upstream author or Mojang Studios. It was written new in Blood after the behaviour of the
> upstream mod.

## What burns a cobweb

| In the hand | Sound | Cost |
|---|---|---|
| Flint and steel | extinguish and flint and steel | 1 durability (Unbreaking counts, none in creative) |
| Torch, soul torch, copper torch | extinguish | nothing |
| Fire charge (not in the original) | extinguish and fire charge | 1 fire charge (none in creative) |

The cobweb is gone without drops and smoke rises from it. Either hand works.
Spawn protection, the world border, adventure mode and spectator mode are respected.
There are no settings.

## Who needs it

Only the server. Players need nothing.

## Better than the original

- **Protected places stay protected.** The original sets the block to air without asking
  whether the player may change it, so it also works in adventure mode.
- **Everyone nearby sees the smoke,** and it rises from the cobweb, not from beside it.
- **Fire charges work too.**

## Install

In the Marrow launcher, or `marrow add burnablecobwebs`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/burnablecobwebs.json`](./tests/e2e/burnablecobwebs.json), passes in the real Minecraft 26.4.1.

## License

Port code: MIT ([`LICENSE`](./LICENSE)). Upstream: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)).
