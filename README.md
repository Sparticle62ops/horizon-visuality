# Visuality (Horizon Rust port)

The 1:1 Rust logic core of [Visuality](https://github.com/PinkGoosik/visuality)
by PinkGoosik (MIT), read upstream at commit fd8e592 (27 Java files / 1,277
lines). Ported for the Horizon client by sparticle.

## Status

Nothing shows in game yet: particle rendering waits on a Horizon client
particle surface, so no hook draws the ported particles (spawn rules,
registries, config and event gates are carried and tested, 17/17 tests).

Pinned to Horizon f00125f61f794aaa3d4e950d301f353b35b6ee3d and horizon-mixins
e59da9094f0c2fdda6c627fe9eff22dec6a906f0.

## Licence

MIT (see LICENSE).
