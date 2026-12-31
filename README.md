# meshac

a native fabric anticheat. it runs on your server, players install nothing.

i made meshac because the anticheats i tried either missed hacks or punished people for having bad wifi. the second one's worse, so that's the one i'm picky about.

this repo is just the downloads and docs. the code isn't here.

## download

grab the jar for your minecraft version from [releases](../../releases).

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

**this is a beta. three checks can punish on 26.4.1, 26.4, 26.3 and 26.1.2, none on 26.2.** they're BounceMotion, ItemUseSpeed and MultiHit. they can kick, temp ban if it keeps happening, and BounceMotion snaps players back. GroundSpeed and GroundSpeedLimit only alert. the three punishing checks have only been tested with scripts driving the real game, never a human player, and 26.4 wasn't run: it rests on identical code. everything else records what it saw and tells your staff, and they decide. treat an alert as a reason to look, not proof. to keep everything to alerts only, set `monitorOnly` to true and remove those checks from `egregiousChecks`.

If you set monitorOnly to true because of the beta.1 warning, it stays true after the update, so nothing punishes until you set it back to false.

read the release notes for what was tested and the known false alerts.

one server rule works out of the box: you can't put a dragon egg (or a shulker or bundle holding one) into an ender chest. `blockDragonEggInEnderChest=false` turns it off.

it doesn't hide terrain, so freecam can still look around underground. Experimental anti-xray, off unless you turn it on. It costs tick time, and one test run showed unexplained position corrections. anti-esp is off in this release. bedrock players aren't checked. if you run geyser, run floodgate too. without it bedrock players are judged as java and can be kicked or temp banned.

## license

all rights reserved.

ai helped with the code and these docs.
