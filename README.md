# meshac

a native fabric anticheat. it runs on your server, players install nothing.

i made meshac because the anticheats i tried either missed hacks or punished people for having bad wifi. the second one's worse, so that's the one i'm picky about.

this repo is just the downloads and docs. the code isn't here.

## download

grab the jar for your minecraft version from [releases](../../releases). nothing's up yet.

| minecraft | jar |
|---|---|
| 26.1.2 | `meshac-26.1.2-<version>.jar` |
| 26.2 | `meshac-26.2-<version>.jar` |
| 26.3 | `meshac-26.3-<version>.jar` |
| 26.4 | `meshac-26.4-<version>.jar` |
| 26.4.1 | `meshac-26.4.1-<version>.jar` |

## install

you need a fabric dedicated server, fabric api and java 25.

1. put fabric api and the meshac jar in `mods/`
2. start the server
3. config is in `config/meshac.json`

## what to expect

**v1 only alerts.** no check kicks, bans or sets anyone back on its own. it records what it saw and tells your staff, and they decide. i haven't proven any check on real players yet, so treat an alert as a reason to look, not proof.

what does act: your staff's `/mesh ban` and `/mesh kick`, and one server rule out of the box: you can't put a dragon egg (or a shulker or bundle holding one) into an ender chest. `blockDragonEggInEnderChest=false` turns it off.

it doesn't hide terrain, so freecam can still look around underground. anti-xray is experimental and off unless you turn it on. bedrock players aren't covered.

## updates

auto update is off unless you turn it on (`"autoUpdate": true`). it only installs releases signed with meshac's release key, and swaps the jar when the server stops.

## license

all rights reserved.

ai helped with the code and these docs.
