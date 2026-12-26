# Vætte

*One vætte per home.*

In Danish folklore, a **vætte** is a small, unseen guardian spirit attached to a place. It keeps the household, punishes neglect, and warns of trouble — quietly, without being asked, and without needing thanks. A *vættelys* ("vætte-light") is the belemnite fossil Danish farmers kept on the windowsill, believed to ward off harm.

We build technology in that spirit: small guardians for homes and neighborhoods that watch and warn, and ask for almost nothing in return.

## The origin myth

When King Harald Bluetooth of Denmark wanted Iceland for his realm, he did not send a fleet. He sent a warlock, swimming ahead in the shape of a whale, to scout the land and see whether it could be taken.

He could not. Driving him back from the east came a dragon, breathing poison; from the south, a great eagle; from the west, a bull that waded out into the fjord; from the north, a rock-giant with an iron staff. The landvættir — the guardian spirits of the land — turned the scout away at every shore. Harald concluded that the land was well defended, and let the matter drop.

Iceland needed no garrison. The place watched itself.

That is the founding idea of Vætte: **a place that watches itself does not need to be watched** — not by kings, not by platforms, not by anyone who does not live there. We build the modern landvættir: small, local, community-owned sensors and warning networks. Not surveillance. Not centralized systems. Guardians.

## What Vætte builds

One device. One app. One network.

- **Vættelys** — the only hardware: one small, mains-powered device per home. Plug it in and it watches, by passive radio listening (drone links, Remote ID, unusual RF). It works headless: no account, no cloud, no configuration.
- **The Vætte app** — the optional control surface. Everything the vætte can do is a function you toggle, not a product you buy.
- **Bålvarde** — the network nobody installs. Named after the beacon fires. It exists as soon as two devices can hear each other, and grows when neighbors opt in.

The vætte's senses — functions, not products:

| Sense | Name | What it does | Default |
| --- | --- | --- | --- |
| Eyes | Udkig | Passive detection: drone video links, Remote ID, unusual RF | on, local only |
| Voice | Varsel | Turns detections into warnings, at the device itself | on |
| Ears | Lyttepost | Share and relay warnings with your neighbors | **opt-in, one toggle** |
| Hands | Gårdbo | Household readiness module in the app | off |
| Mirror | Vættesyn | Periodic report of what outsiders can see of your home | off |

## Principles

1. **Passive only.** Vætte equipment listens. It never jams, interferes, or countermeasures. A warning, never a weapon.
2. **Local first.** Everything works with the internet down. Cloud is an optional extra, never a dependency.
3. **Private by default, community by one opt-in.** Nothing leaves your home unless you flip exactly one switch — and that switch is labeled in plain language.
4. **Warnings are public goods.** When we warn, we warn in plain text, readable by anyone. A beacon fire serves everyone who can see it.
5. **Minimal hardware.** One device per home is enough to participate in everything. We will not invent new SKUs to solve software problems.
6. **Set it and forget it.** The vætte's highest virtue is reliability. Sensible defaults, no maintenance theatre, no chatty notifications. A guardian that demands attention is a nuisance, not a guardian.

## Repositories

| Repository | What it is | Status |
| --- | --- | --- |
| [baalvarde](https://github.com/vaette/baalvarde) | The alert protocol: native signed packets + plain-text bridge onto Meshtastic/MeshCore meshes | active, v0.1 draft |
| vaettelys | Vættelys device firmware | planned |
| vaette-app | The companion app | planned |
| skjoldgrund | Offline, printable preparedness playbooks | planned |

## Status

Very early. The protocol is being drafted; no hardware exists yet. Progress happens in [baalvarde](https://github.com/vaette/baalvarde) — open an issue there to contribute.
