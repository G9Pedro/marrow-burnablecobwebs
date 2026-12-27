# Parity with Burnable Cobwebs

Upstream: [Raik176/burnable-cobwebs](https://github.com/Raik176/burnable-cobwebs), commit
`fed4a43`, version 0.2.2, MIT. The published jar `burnable_cobwebs-fabric-0.2.2+1.21.9.jar`
does the same as the repository.

| Upstream | Here |
|---|---|
| Right click a cobweb with flint and steel: it becomes air, 1 damage | The same |
| Right click with a torch block item (torch, soul torch, copper torch): it becomes air, the torch is kept | The same for these three. Torches of other mods are not known |
| Nothing is placed or lit beside the cobweb | The same (the click is cancelled) |
| Extinguish sound, volume 0.75, pitch 0.75 to 1.0 at random | The same, the pitch depends on the position |
| 10 to 24 smoke particles, only on the client of the player who clicks | 17 smoke particles, seen by everyone near |
| `burn.ogg` and `sounds.json` are shipped, no code plays them | Left out |
| Needed on both sides | Needed on the server only |

## Better than the original

| What | Proof |
|---|---|
| Asks `player_may_interact` and does nothing in adventure and spectator mode. Upstream calls `setBlockAndUpdate` with no check (`BurnableCobwebsModCommon.blockInteractEvent`) | test "adventure mode, spectators and protected blocks keep the cobweb and the item" |
| The smoke is sent by the server and centred on the block. Upstream uses `addParticle` at `x + 0.5 + nextFloat()`, so it lies beside the block and only the clicking player sees it | test "flint and steel burns a cobweb away and is worn by one" |
| A fire charge works and is used up, not in creative | test "a fire charge in either hand is used up" |