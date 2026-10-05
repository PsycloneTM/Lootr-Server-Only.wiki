## Commands

Operators (permission level 2). Running `/lootr` with no arguments prints a usage line.

### Targets

`info`, `reset`, `refresh`, `decay`, `id`, `openers` and `open_as*` act on the container you are
standing on. For `id`, `refresh`, `decay` and `open_as*` that is how upstream's commands work too.
(Upstream's `openers` instead takes coordinates; see [Differences from upstream's command list](#differences-from-upstreams-command-list).)
The target is the block entity at the command's position, else the
one directly below it (standing on top of a chest), else a chest minecart within a block.

**Deprecated:** the explicit `block <pos>` and `entity <target>` forms (shown as optional below) still
work but print a deprecation warning and may be removed. They are only needed from a command block or the
console, where there is no one standing anywhere.

An object only has state once somebody has looted it; before that the commands say so.

### Inspecting and resetting

- `/lootr info [block <pos> | entity <target>]`: how many players/teams have looted it, and the
  refresh and decay timers.
- `/lootr reset [block <pos> | entity <target>]`: forget everyone's loot so the next open by anyone
  rolls fresh loot.
- `/lootr id [block <pos> | entity <target>]`: the stable Lootr id of the object's state.
- `/lootr openers [block <pos> | entity <target>]`: everyone who has opened it, plus how many
  players have it open right now. The list is kept across refresh, reset and `clear`.
  Names come from the server's player cache; a name that can't be found is shown as a UUID.
- `/lootr refresh [block <pos> | entity <target>]` and `/lootr decay [block <pos> | entity <target>]`:
  force the refresh or decay due **now** and run the normal path. This differs from upstream, where
  the same commands only start the container's timer with the full configured delay (and are marked
  deprecated in upstream's wiki). Both refuse if the feature is not enabled for that object, and wait
  if someone has it open; the container then refreshes or decays as soon as the last viewer closes it.
- `/lootr clear <players>` and `/lootr cclear <players>`: forget everything those players have
  looted, so they can loot every container, pot, suspicious block and item frame again. `cclear`
  is the same command; both accept entity selectors such as `@p`. It is **lazy**: nothing walks the world's containers, so entries are invalidated per player and overwritten the next time that player loots them.
  With `team_loot` on it clears the whole team's shared record.

### [Item frames](Features-in-detail#item-frames)

- `/lootr frame mark <target>` and `/lootr frame unmark <target>`: make one item frame a loot
  frame, or stop it being one. See [Item frames](Features-in-detail#item-frames). `mark` refuses fixed,
  invisible, empty and map frames. `unmark` does not clear who has already taken a copy; use
  `reset` for that.

### Creating loot containers

- `/lootr chest|barrel|trapped_chest|shulker|pot|gravel|sand|cart [<table>]`: create that kind of
  loot container at the command's position (your feet, from a player). It is a plain vanilla block
  or chest minecart with a vanilla loot table, so it behaves exactly like a structure-generated
  one. Without a table one is picked at random from the tables that suit the kind and that your
  loot-table filters leave managed (`chests/*`; `pots/*` as well for pots; `archaeology/*` for
  suspicious sand and gravel). A table the filters exclude, or that does not exist, is refused; in
  a dimension Lootr is disabled for, it is created with a warning that it will not be per-player.
  The position must be empty. Tab-completion lists the suitable tables.

### Re-scanning chunks

- `/lootr force_chunk`, `/lootr force_radius <radius>` (1 to 16) and `/lootr force_all`: run the
  chunk discovery scan on demand, so already-looted containers join the decay and refresh trackers
  even with `start_decay_while_ticking` / `start_refresh_while_ticking` off. They also wake tracked
  containers that were parked waiting for their chunk to load, which is the equivalent of upstream's
  "added to the processing queue again". They need `decay_value` or `refresh_value` above 0 and only
  look at chunks that are already fully loaded; nothing is loaded or generated. `force_all` covers
  the chunks within view distance of each online player plus `/forceload`ed chunks, in every
  dimension Lootr is enabled for. The reply reports how many containers were newly added to each
  tracker and how many were re-queued. Safe to run twice.

### Viewing another player's loot

- `/lootr open_as <player> [block <pos> | entity <target>]` and
  `/lootr open_as_uuid <uuid> [block <pos> | entity <target>]`: open a **read-only copy** of what
  that player (or loot key) has left in a chest, trapped chest, barrel, shulker box or chest
  minecart. You can't take or move anything, so the player's real entry never changes. It never
  rolls loot: if they have not looted it, it says so, and nothing is credited to anyone (no
  advancement, `generate_loot` trigger or stat). With `team_loot` on, the entry is the team's; for
  an offline player's team that can't be resolved, so use it while they are online.

### Config

- `/lootr reload` (**Fabric only**): re-read `config/lootr_serveronly.json` without a restart.
  NeoForge picks up config file changes by itself. A malformed file is backed up to `.bak` and
  replaced with defaults, exactly as at startup.

### Not implemented

`/lootr custom-chest`, `custom-area` and `custom-map <level>` create and convert upstream's custom
inventories, which are loot containers not tied to a loot table and need a custom block. This
project registers no blocks, so there is nothing server-only to port.

### Differences from upstream's command list

- Upstream's `id`, `refresh`, `decay` and `open_as*` act only on the container you are standing on.
  Here that is the default; the `block` / `entity` targets are kept as deprecated extras.
- Upstream's `openers` takes coordinates (`/lootr openers <x y z>`). Here `openers` acts on the
  container you are standing on, like the others, and `openers block <pos>` is the closest equivalent
  of upstream's form. `/lootr openers <x y z>` without the `block` keyword is not accepted.
- `info`, `reset` and `frame mark|unmark` do not exist upstream.
- `refresh` and `decay` are marked deprecated in upstream's wiki. Here they are working commands that
  act immediately, whereas upstream's start the timer with the full configured delay.
- Upstream's `/lootr cull` is not implemented: state is saved with each block entity or entity, so
  there are no separate data files to cull.

The spawn, `force_*` and `open_as*` commands are not build-verified. (see [Verification status](Development-notes#verification-status)).