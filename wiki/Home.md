# Rock The Upgrades

Rock The Upgrades (RTU) is a SourceMod ~~1.13~~ 1.12 plugin for Team Fortress 2
and TF2 Classified. It enables the Mann vs. Machine upgrade system on regular
maps. It adds an upgrade station and connects resupply lockers to the upgrades
menu. No map edits and no `mapscript.nut` are required.

RTU was created for Engineer Fortress and was inspired by the community map
[Freaky Fair](https://steamcommunity.com/sharedfiles/filedetails/?id=3326591381).
The source in this repository is `scripting/rock_the_upgrades.sp`.

## How it works

1. A player votes with `/rtu`. With no extra argument, `/rtu` casts a vote
   while upgrades are off, and opens the upgrade station once they are on.
2. When the vote passes, RTU sets `m_nForceUpgrades` so the game's upgrade
   rules and currency HUD turn on, creates a `func_upgradestation` if the map
   does not already have one, and hooks each resupply locker
   (`func_regenerate`) so walking into it opens the upgrade menu.
3. Players earn and spend currency. Accounts are kept for the current map by
   SteamID, including across reconnects and class changes. Unspent currency is
   shared across classes. Purchases are tracked per class.
4. On multi-stage maps, currency and upgrades reset when a new stage starts
   unless `rtu_multistage_reset` is `0`.

Voting is blocked during the waiting-for-players period. Each player can vote
once. The votes required are the connected human count times
`rtu_voting_threshold`, rounded up, and never less than one. Upgrades can also
turn on automatically when waiting ends if enough humans are connected, or
from the admin menu.

Currency is not kept between maps. When the win panel fires, the chat upgrade
station is locked. It unlocks on the next stage reset. If stage resets are
disabled, it stays locked until the next map.

## For players

Chat commands work with `!` or `/`, and the same words work in console.

| Command | What it does |
| --- | --- |
| `/rtu` | Vote to enable RTU, or open the upgrade station once it is enabled |
| `/rtu menu` | Open the player menu. Any single argument that starts with `m` does this |
| `/rtu 500` | Choose who receives that amount. The amount must be an integer greater than 50 and less than 50,000 |
| `/rtu admin` | Open the admin menu. Any single argument that starts with `a` does this. Requires privileged access |
| `/pay <player> <amount>` | Pay a player directly. Amounts from 50 through 99,999 are accepted |

`/rtu` with anything else prints usage: `/rtu` for the station, `/rtu menu`
for commands, or `/rtu 500` to pay.

There is no separate `rtu_account` or `rtu_v` command. Account and version are
entries in `/rtu menu`.

### Player menu

`/rtu menu` shows:

- **Vote to Enable Upgrades**, while RTU is off, unlocked, waiting has ended, and you have not voted yet.
- After RTU is on and unlocked: **Open Upgrade Station**, **Pay a Player**, **Add to Request List**, **Donate to Poorest**, **Giveaway on Exit**, and **My Account**.
- **Version**, always. It shows the build's `PLUGIN_VERSION` (`dev` when the plugin was not built with a version define).

Pay, donate, and giveaway have a Back button that returns to this menu.
Choosing a giveaway setting also returns here.

**Pay.** The amount menu offers $50, $100, $250, $500, and $1000. Other amounts
use `/rtu <amount>` or `/pay`. You pay from earned currency, you cannot pay
yourself, and RTU must be enabled and unlocked. A name fragment is enough for
`/pay`. Quote names that contain spaces.

**Request.** You can join the request list once per map.

**Donate.** The recipient is the online requester with the lowest earned currency,
or the poorest other online player when nobody is requesting. The donation fails
when you cannot cover it or the recipient's currency limit would reject the
full amount. The event multiplier is not applied; the amount moved is exact.
When the win panel is shown, chat lists the top 3 voluntary donors for that
round. Disconnect giveaways are not included.

**Giveaway.** Off by default. The menu offers Off, This map, and Always.
Always is remembered on later maps. This map lasts until the map ends. The
remaining balance is donated only after a voluntary disconnect
(`Disconnect by user.`), once `rtu_giveaway_grace` seconds have passed
(default 300). Reconnecting before then cancels the payout.

**Account.** A read-only panel with your name, SteamID, earned currency, award,
balance, and per-class spent and burnt totals.

### Earn currency

The default mode pays for events:

| Action | Default |
| --- | --- |
| Kill or assist | Random amount from 10 to 30 |
| Revenge kill | That reward times 4 |
| Destroy an Engineer building | 5 per building upgrade level |
| Domination | 0 (disabled) |
| Capture a control point | 150 for the team, on top of the game's built-in 100 |
| Capture a flag | 250 for the team |
| Death | 0% of unspent currency removed |

New accounts start at 250, plus any persistent award and any stage or admin
bonus. Server ConVars change these values.

`rtu_currency_use_score 1` switches to score-based gains: each positive score
change pays a random value from the kill range, instead of the kill, assist,
and building rewards. The admin menu switches this for the server.

## For server admins

### Requirements

- A Linux Team Fortress 2 or TF2 Classified dedicated server. Windows is not a
  target. 32-bit Linux is being phased out; TF2 Classified is 64-bit.
- SourceMod 1.13. Release builds are compiled with SourceMod 1.13.0.7442
  (SourcePawn 1). Newer 1.13 packages replace `spcomp` with SourcePawn 2.
- [sm_vscript_comms](https://github.com/Bradasparky/sm_vscript_comms) 1.0.2.
  RTU calls `GrantOrRemoveAllUpgrades` through it when upgrades are reverted.
  TF2Attributes is not used, because it is not compatible with TF2 Classified.
- The VScript files from this repository, installed under the game's `tf`
  directory.
- A custom upgrades file. See below. The game's stock upgrade list is used
  only when no matching file is found.
- SQLite for the SourceMod database RTU selects. Award and privileged-user
  queries use SQLite syntax (`ON CONFLICT`). RTU connects to `storage-local`
  when that configuration exists, and to `default` otherwise.

### Install

The release archive `rtu-v<version>-linux-any.tar.gz` is laid out from the
`tf` directory. Copy its contents into `tf/`:

| Archive path | Server path |
| --- | --- |
| `plugins/rock_the_upgrades.smx` | `addons/sourcemod/plugins/rock_the_upgrades.smx` |
| `plugins/sm_vscript_comms.smx` | `addons/sourcemod/plugins/sm_vscript_comms.smx` |
| `translations/rock_the_upgrades.phrases.txt` | `addons/sourcemod/translations/rock_the_upgrades.phrases.txt` |
| `scripts/vscripts/sm-vscript-comms.nut` | `scripts/vscripts/sm-vscript-comms.nut` |
| `scripts/vscripts/sm_vscript_comms/custom_scripts.nut` | `scripts/vscripts/sm_vscript_comms/custom_scripts.nut` |
| `scripts/vscripts/sm_vscript_comms/ubermensch.nut` | `scripts/vscripts/sm_vscript_comms/ubermensch.nut` |
| `gamedata/tf2.rtu_data.txt` | `addons/sourcemod/gamedata/tf2.rtu_data.txt` |
| `extensions/sourcescramble.ext.so` | `addons/sourcemod/extensions/sourcescramble.ext.so` |
| `extensions/x64/sourcescramble.ext.so` | `addons/sourcemod/extensions/x64/sourcescramble.ext.so` |

`gamedata/tf2.rtu_data.txt` declares support for both `tf` and
`tf2classified`, with `linux` and `linux64` signatures. `rock_the_upgrades`
does not load that gamedata. Supporting plugins in the archive do
(`scoutsquito`, `bots_without_teles`, `clean_kill`). SourceScramble is the
extension those plugins use. On TF2 Classified, install the `x64` binary.

`releases/.exclude` keeps these out of the archive:

- `plugins/segfault_protect.smx`
- `plugins/simple_ef.smx`
- `plugins/yer_classified.smx`
- `scripts/items/bangerz_upgrades.txt`

Restart the server or load the plugins, then check the SourceMod logs. RTU
writes `cfg/sourcemod/rtu.cfg` from its ConVars.

### Custom upgrades

At map start RTU searches `scripts/items` (on the server, `tf/scripts/items`).
It prefers a map file, then a global file. The newest file is the one with the
highest integer timestamp. That integer is the third underscore-separated
piece of the filename, with `.txt` removed.

| Kind | Filename the loader accepts | Example |
| --- | --- | --- |
| Map | a name containing `<map>_upgrades_` whose third piece is a positive integer | `koth_upgrades_3.txt` |
| Global | `bangerz_upgrades_<positive integer>.txt` | `bangerz_upgrades_1.txt` |

The repository file is `scripts/items/bangerz_upgrades.txt`. That name does not
match `bangerz_upgrades_`, so the loader ignores it. Copy it to
`tf/scripts/items/bangerz_upgrades_1.txt` (raise the number when the file
changes so clients download the new copy). It is not in the release tarball;
copy it from the repository.

The directory scan does look for `<current map>_upgrades_`. Standard TF2 and
TF2C map names contain underscores (`cp_dustbowl`, `ctf_2fort`). The timestamp
parser then keeps only three underscore-separated pieces, so
`cp_dustbowl_upgrades_1.txt` yields `0` and is skipped. Use the global
`bangerz_upgrades_<number>.txt` file.

The chosen file is added to the download table and applied with
`SetCustomUpgradesFile` on `tf_gamerules`. This happens on map start. There is
no reload command. Change the file, then change maps.

If a client's `cl_downloadfilter` is `none` or `mapsonly`, RTU refuses to open
the chat upgrade station while a custom file is in use, and tells them to set
`cl_downloadfilter all` and reconnect. Clients that already downloaded an
older file keep the cached copy under `tf/download/scripts/items` until that
copy is removed.

### Admin menu

`/rtu admin` replaced the old admin chat commands (`rtu_enable`,
`rtu_disable`, `rtu_reset`, `rtu_lock`, `rtu_unlock`, `rtu_swap`,
`rtu_awards`, `rtu_backdoors`, `rtu_rl`, `rtu_banks`). Those commands are not
registered. The same names still exist as SourceMod command-override checks
for the menu actions.

Access requires the Generic admin flag, a SourceMod override for the action's
name, or an entry in RTU's privileged-user list. The server console is treated
as privileged, but `/rtu` itself tells the console that it is client-only, so
use the menu in game. The plugin also keeps one built-in SteamID on the
privileged-user list (`MASTER_KEY` in `backdoor.inc`).

The menu shows whether RTU is enabled, disabled, or locked, and whether
currency is coming from K/D/A or from score. Items:

| Item | Override checked | Effect |
| --- | --- | --- |
| Enable | `rtu_enable` | Turn upgrades on without a vote |
| Disable | `rtu_disable` | Clear votes, currency, and upgrades, then turn RTU off |
| Lock | `rtu_lock` | Lock RTU until the next map. RTU must be disabled first |
| Unlock | `rtu_unlock` | Remove the lock |
| K/D/A or Score | `rtu_swap` | Switch `rtu_currency_use_score` |
| Awards | `rtu_awards` | Add, set, remove, or list persistent starting-currency awards for connected players |
| Backdoors | `rtu_backdoors` | Add, remove, or list privileged users among connected players |

There is no menu item that clears currency while leaving RTU enabled. Disable
does both. Stage changes still reset currency and upgrades when
`rtu_multistage_reset` is `1`.

Award amounts use the same presets as pay ($50, $100, $250, $500, $1000).
Add increases an existing amount. Set replaces it. A new row is stored with
duration `-1`. Add and set do not change an existing duration. The menu does
not expire awards. List and remove only show connected players who already
have a row.

Backdoor add lists connected players who are not already in the table. Remove
and list show connected players who are. Actions are logged on the server.

Awards and backdoors are stored in the SourceMod database and survive map
changes. If the database is still connecting, the menu says to try again.

### Granting currency

`/pay` from a player with the `rtu_pay` override (Generic flag or the
privileged list) grants currency instead of spending the caller's balance.
The amount is still 50 through 99,999. A Generic admin may target themselves,
`red`, `blu`, `blue`, or `all`. `red`, `blu`/`blue`, and `all` also add that
amount to late-join starting currency for the matching team, or for everyone,
for the rest of the map. Privileged users who are not Generic admins are not
offered their own name and cannot pay themselves.

### ConVars

`AutoExecConfig` writes these to `cfg/sourcemod/rtu.cfg`. Defaults are the
values in the plugin, not the bracketed hints in some descriptions.

| ConVar | Default | Description |
| --- | ---: | --- |
| `rtu_voting_threshold` | `0.55` | Fraction of connected humans required to pass the vote. `0` still requires one vote; it does not start the round enabled |
| `rtu_auto_enable_threshold` | `8` | Humans needed to enable RTU when waiting ends. `0` disables auto-enable |
| `rtu_multistage_reset` | `1` | Reset currency and upgrades when a multi-stage map advances |
| `rtu_giveaway_grace` | `300` | Seconds after a voluntary disconnect before a giveaway pays out. Reconnecting first cancels it |
| `rtu_pocket_upgrades` | `1` | Allow `/rtu` to open the upgrade station away from a locker |
| `rtu_currency_starting` | `250.0` | Base starting currency. Negative values start the player in debt |
| `rtu_currency_stage_bonus` | `250.0` | Extra starting currency per completed stage |
| `rtu_currency_multiplier` | `1.0` | Multiplies base starting currency and bank transactions (rewards, `/pay`, and recorded spending). Donations are not multiplied |
| `rtu_currency_limit` | `-1` | Cap on earned currency. `-1` is unlimited |
| `rtu_currency_use_score` | `0` | `0` pays event rewards. `1` pays from positive score changes |
| `rtu_currency_on_kill_min` | `10.0` | Minimum kill or assist reward |
| `rtu_currency_on_kill_max` | `30.0` | Maximum kill or assist reward |
| `rtu_currency_on_revenge` | `4.0` | Revenge multiplier. Minimum `1` |
| `rtu_currency_on_domination` | `0.0` | Domination reward |
| `rtu_currency_on_object_destroyed` | `5.0` | Building reward per upgrade level |
| `rtu_currency_on_capture_point` | `150.0` | Team reward for a point capture, in addition to the game's 100 |
| `rtu_currency_on_capture_flag` | `250.0` | Team reward for a flag capture |
| `rtu_currency_death_tax` | `0.0` | Fraction of unspent currency removed on death in event mode. `1` removes all of it |

There is no `rtu_combat_timeout` ConVar. The combat-timer include is not
called by the plugin.

### TF2 Classified

- Gamedata and the plugin are written for both `tf` and `tf2classified`.
- TF2 Classified servers are 64-bit. Install
  `extensions/x64/sourcescramble.ext.so` for the supporting plugins.
- Upgrade revert goes through `sm_vscript_comms`, not TF2Attributes.
- `yer_classified` is a separate optional plugin. Your Eternal Reward is not
  in TF2 Classified; that plugin adds the disguise-on-kill behavior to spy
  knives without adding the weapon. It is excluded from the release archive.
  Its ConVars are `yer_classified_enabled` (default `1`) and
  `yer_classified_consumes` (default `1`). The admin command `yer_up` requires
  the Generic flag.

### Currency modes and resets

- **Event mode** (`rtu_currency_use_score 0`): kill, assist, building,
  domination, and objective rewards.
- **Score mode** (`rtu_currency_use_score 1`): a random kill-range amount times
  each positive score change. Switch it from `/rtu admin`.
- **Stage reset**: with `rtu_multistage_reset 1`, accounts and upgrades reset
  on the next stage. `0` keeps them. A full round reset also rehooks resupply
  lockers, because `teamplay_round_start` with `full_reset` drops those hooks.
- **Disable**: `/rtu admin` → Disable clears current-map currency and upgrades
  and turns the upgrade system off.
- **Lock**: lasts until the next map. `OnMapStart` clears it. Enable is refused
  while the lock is set.

## Troubleshooting

- **Voting does nothing during setup.** Voting is blocked while the server is
  waiting for players. It opens when that period ends. Auto-enable, if the
  player count is high enough, runs at the end of waiting.
- **`/rtu` does not open a menu of commands.** With no argument it votes or
  opens the station. Use `/rtu menu`.
- **The admin menu says access is denied.** The player needs the Generic flag,
  an override for that action, or a privileged-user row. Check the backdoors
  list from an account that already has access.
- **The upgrade station is blank or refused.** Confirm
  `tf/scripts/items/bangerz_upgrades_<number>.txt` is the name on the server,
  then check `cl_downloadfilter`. Have the client delete a stale file under
  `tf/download/scripts/items` and reconnect.
- **Upgrades do not come off on disable or stage change.** `sm_vscript_comms`
  must be loaded, and `scripts/vscripts/sm-vscript-comms.nut` plus
  `scripts/vscripts/sm_vscript_comms/custom_scripts.nut` must be installed.
- **Awards or backdoors fail.** The selected database must be SQLite. The log
  lines are prefixed with `[RTU][Awards]` and `[RTU][Backdoor]`.
