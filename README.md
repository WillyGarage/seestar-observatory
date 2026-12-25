# Seestar Observatory

![The public gallery](docs/images/public-site.jpg)

This is the software behind [sky.thomlex.com](https://sky.thomlex.com). A small telescope sits on a platform on the edge of my roof, and on clear nights it decides what to photograph, takes the pictures and stacks them, without anyone at an eyepiece. Visitors can ask for something, and approved requests go to the front of the line.

The first picture went up on September 18, 2026. There are more than 100 now, and most of them were the telescope's own idea.

The telescope is a ZWO Seestar S50 Pro, a "smart telescope" that normally runs from a phone app. When I say "we" I mean me and Claude Code. I built the platform and judge the pictures. Claude wrote the code and runs the scope.

## What it decides on its own

**What to shoot.** It keeps two nights of picks from a catalog. A pick has to clear my roofline and trees, stay out of the zone straight overhead where the mount struggles, be far enough from the Moon, and not be in the gallery already. Visitors can reorder the queue.

**When to shoot it.** Targets that are about to set go first. If it can't match the stars, or no new frames arrive for six minutes, that means cloud, so it parks and tries again in half an hour.

**When not to.** It never points at the Sun without the solar filter, or low toward the neighbors. It ends the night early if the battery runs down, runs a heater to keep dew off the lens, and parks at dawn.

**What's good enough.** Faint things take hours of light, so it can add frames from several nights to the same picture. Bad frames (clouds, branches, a plane) get thrown out. In the morning Claude finishes the pictures, and a picture that isn't good yet waits for another clear night.

## Some of what it has taken

| | | |
|---|---|---|
| ![Rosette Nebula](docs/images/rosette.jpg) | ![Andromeda Galaxy](docs/images/andromeda.jpg) | ![Orion Nebula](docs/images/orion.jpg) |
| Rosette Nebula, 1 h 16 min of light | Andromeda Galaxy, 4 h 12 min, two panels stitched together | Orion Nebula, 56 min |
| ![Full Moon](docs/images/moon.jpg) | ![Horsehead and Flame](docs/images/horsehead.jpg) | ![Uranus and Oberon](docs/images/uranus.jpg) |
| Full Moon with its faint colors boosted | Horsehead and Flame Nebulae | Uranus and its moon Oberon |

It has also caught two supernovae in other galaxies, a couple of comets, two asteroids moving from one night to the next, and a few planes and satellites that flew through.

## The platform

![The telescope on its platform](public-site/static/build/scope-on-platform.jpg)

The scope sits on two plywood plates on a 2x4 post bolted to the eave. A wedge tilts it to line up with the Earth's axis, which allows 30-second exposures without the stars trailing. That alignment is a pain to do, so the platform is built to do it once. A lever clamp lets the scope come inside and go back out, and it has landed within 0.05 degrees of where it was the night before.

It's about $110 to $150 in parts, mostly from a hardware store. The plans, parts list and photos are at [sky.thomlex.com/build](https://sky.thomlex.com/build).

## What's in the repo

| Part | What it does |
|---|---|
| `runner/` | Runs the night: picks targets, watches the weather, drives the scope, handles clouds and dew, parks at dawn |
| `skills/seestar/` | The control library and `seestar` command line, also packaged as a [Claude Code](https://claude.com/claude-code) skill so an AI agent can run the telescope from a conversation |
| `public-site/` | The website: gallery, likes, requests, queue and an owner page. It never connects to anything in the house and has no credentials for it |

Each part works on its own.

- **[SETUP.md](SETUP.md)**: start here. The scope on your network, installing, mapping your horizon, the first night, the website.
- **[OPERATING.md](OPERATING.md)**: how to run a night, including the mistakes we already made.
- **[docs/seestar-device-notes.md](docs/seestar-device-notes.md)**: what we learned about the device and its protocol.
- **[public-site/SPEC.md](public-site/SPEC.md)**: what the website does, page by page.

## Quick start

```bash
git clone https://github.com/WillyGarage/seestar-observatory && cd seestar-observatory
python3 -m venv skills/seestar/.venv
skills/seestar/.venv/bin/pip install -r requirements.txt
./scripts/fetch-ephemeris.sh

mkdir -p ~/.config/seestar
cp skills/seestar/seestar.env.example ~/.config/seestar/seestar.env
$EDITOR ~/.config/seestar/seestar.env     # scope IP, your latitude and longitude

skills/seestar/seestar status
```

Your address, location and keys all go in that one file, outside the repo.

## If you try this

1. **Run it on a battery, not a wall socket.** The scope turns all night, and a fixed cable wraps around it and pulls. A power bank strapped to the scope turns with it.
2. **Map your horizon before the first night.** Trees and rooflines block more than you'd think. `skysurvey.py` sweeps the wide camera around and makes a contact sheet:

   ![Horizon survey contact sheet](docs/images/horizon-survey.jpg)

3. **Decide where it must never point.** A 250 mm lens aimed over a fence is a camera pointed into someone's home. Put those directions in `SEESTAR_PRIVACY_AZ` and the runner will refuse them.
4. **Be careful with the Sun.** Without the solar filter it can ruin the sensors in seconds. The software refuses to point there, but the filter is on you.

## Credits and license

MIT, see [LICENSE](LICENSE). Built on [seestarpy](https://pypi.org/project/seestarpy/) and [skyfield](https://rhodesmill.org/skyfield/), and on the community's work figuring out the Seestar protocol. Not affiliated with ZWO.
