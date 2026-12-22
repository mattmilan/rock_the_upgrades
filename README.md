# Rock The Upgrades

A SourceMod plugin for Team Fortress 2 which enables MvM upgrades on any map - no mapscript.nut or map editing required.

## Overview

Players can chat `/rtu` to add a vote, similar to "Rock the Vote". Once enough votes are received

- the `m_nForceUpgrades` netprop is activated, enabling the upgrades system and currency HUD
- a `func_upgradestation` is added if not already present
- the touch events of each resupply locker (`func_regenerate`) are hooked to open/close the upgrades menu
- human clients are given 250 starting currency

After a vote passes, players can chat `/rtu` to open the upgrades menu.

Use `/rtu menu` for Request, Donate, and Giveaway. Requesting is limited to once per
map and stays off public chat. The donate menu shows how many players are
requesting, without names. A requester is removed from the list after receiving a
donation and told privately. Donations go to the online requester with the lowest
earned currency, or the poorest other online player if no requesters are available.
`/rtu_request` and `/rtu_donate <amount>` provide command equivalents. Giveaway is
off by default. The menu offers Off, This map, and Always. Always is remembered
for that player on later maps. This map lasts until the map ends. The remaining
balance is donated only after a voluntary disconnect (`Disconnect by user.`), once
`rtu_giveaway_grace` seconds have passed (default 300). Reconnecting before then
cancels the payout. A donation requires sufficient funds and a recipient whose
currency limit permits the entire transfer. When the win panel is shown, the top 3
voluntary donors for that round are announced in chat. Disconnect giveaways are
not counted. The payment, donation, and giveaway menus have a Back
button to return to the player menu. Choosing a giveaway setting also returns
to the player menu.

Privileged players can use `/rtu admin` to view the upgrade and scoring status,
control upgrades and currency mode, and manage persistent awards and backdoor
access for connected players. Award
amounts use the payment presets; existing award durations are preserved and new
awards are permanent. These menus also enforce the corresponding command access
overrides. The awards and backdoor menus include help pages.

Currency is earned individually from kills, assists, and destructions.

Currency is earned for the whole team from point and flag captures.

See the [Wiki](https://github.com/mattmilan/rock_the_upgrades/wiki) for more details.

## Setup

Copy the required files into the following locations

```cmd
../tf/addons/sourcemod/translations/rock_the_upgrades.phrases.txt
../tf/addons/sourcemod/plugins/rock_the_upgrades.smx
../tf/addons/sourcemod/plugins/sm_vscript_comms.smx
../tf/scripts/vscripts/sm-vscript-comms.nut
../tf/scripts/vscripts/sm_vscript_comms/custom_scripts.nut
```

then connect to your server and chat `/rtu` to see the plugin in action.

## Deployment

Configure `./deploy/.env` using `./deploy/.env.example`, then run `./deploy.sh`
from the project root. Select `1`, `2`, or `3` for one server, or press Enter to
deploy to all three. Plugins are compiled once, and deployment stops if a step
fails. The VScript destination directory is created on each selected server if
needed.

Compilation is skipped when no files under `scripting` have changed since the
last successful compile and all compiled plugins are present. Delete
`.compile_timestamp` in the project root to force a rebuild.

## Development Troubleshooting

If `.sp` / `.inc` files compile in deploy scripts, but VS Code still shows missing include errors:

1. Run `SM: Doctor` from the command palette.
2. Click the SourcePawn Studio item in the VS Code status bar to refresh project state.
3. If diagnostics still persist, run `Developer: Reload Window`.

This workspace expects SourcePawn Studio to know both include roots:

- `scripting/include` (project includes)
- `sourcemod/scripting/include` (core and vendor sourcemod includes)

These are configured in `.vscode/settings.json`.

The command menu is organized under `scripting/include/rock_the_upgrades/`:
`command_menu.inc` contains shared helpers. The `menus/` subfolder contains the
player, pay, account, version, and admin menus. Players can view the version
panel through `/rtu menu`.

## Segfault protection

`segfault_protect.smx` provides shared crash detection to plugins compiled with
`scripting/include/segfault_protect.inc`. Deploy the provider alongside those
plugins. Follow the include's example: check `SegfaultProtect_Start` before
initialization and call `SegfaultProtect_End(true)` after initialization.

The provider creates `addons/sourcemod/data/segfault_protect.cfg` and
`addons/sourcemod/data/segfault_status.txt`. See the examples in `references/`.
Edit configuration or clear a `DISABLED` status while the provider is stopped.
An interrupted watched interval is treated as a suspected crash, not proof of
which plugin caused it; blocked plugins must be manually re-enabled.

One configured plugin uses single mode; two or more use multi mode, even if some
are ignored or not loaded. In single mode, pass `extendedTracking = true` and
call `SegfaultProtect_End()` later to protect usage beyond startup. In multi mode
only startup is protected, and every plugin must call `End(true)` at the end of
its startup. When a second plugin is first registered, the provider switches to
multi mode and clears the first plugin's outstanding single-mode interval.
Preconfigure all participating names to use multi mode from the first startup.
Normal plugin or provider unload also clears active intervals. Do not reload the
provider while participating plugins are running; reload the participating
plugins too so they register again.

## Acknowledgements

Inspired by the community map [Freaky Fair](https://steamcommunity.com/sharedfiles/filedetails/?id=3326591381)

Designed for Engineer Fortress [Bangerz.tf](Bangerz.tf)

Depends on [SMVscriptComms](https://github.com/Bradasparky/sm_vscript_comms).

Created in collaboration with Dynamilk, owner and operator of [Bangerz.tf](Bangerz.tf)

## Future Plans

Custom Upgrades

Documentation

Code cleanup
