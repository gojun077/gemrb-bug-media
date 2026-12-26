# GemRB bug report media

Screenshots and recordings for bug reports I file with [GemRB](https://github.com/gemrb/gemrb), the open source engine for Infinity Engine games. Each folder belongs to one bug.

Please keep existing files in place under the same names: the reports link to them.

| Folder | Bug | Report |
| --- | --- | --- |
| [world-map-unreachable](world-map-unreachable) | Baldur's Gate Trilogy: every world map location is unreachable after a scripted area move | [gemrb/gemrb#2705](https://github.com/gemrb/gemrb/issues/2705), fix in [#2707](https://github.com/gemrb/gemrb/pull/2707) |
| [petrified-statue-removed](petrified-statue-removed) | Baldur's Gate Trilogy: Branwen's statue disappears from the Nashkel Carnival after leaving the area | [gemrb/gemrb#2709](https://github.com/gemrb/gemrb/issues/2709), fix in [#2708](https://github.com/gemrb/gemrb/pull/2708) |

## world-map-unreachable

The first four files show the same Baldur's Gate Trilogy save, made in AR6600, and the same click on the north exit. GemRB is at commit ca0f85f51. The last two show plain Baldur's Gate after `LeaveAreaLUA` moved the party from the Carnival (AR4900) to AR3500, with GemRB at commit 7be01c551.

| File | Shows |
| --- | --- |
| [unpatched-world-map.png](world-map-unreachable/unpatched-world-map.png) | The world map opens in the wrong place, with every location blue |
| [unpatched-north-exit.mp4](world-map-unreachable/unpatched-north-exit.mp4) | The same, recorded from the click on the exit |
| [patched-world-map.png](world-map-unreachable/patched-world-map.png) | With the proposed patch, the map opens at the party's position |
| [patched-north-exit.mp4](world-map-unreachable/patched-north-exit.mp4) | With the patch, the party travels on to AR6900 |
| [bg1-unpatched-world-map.png](world-map-unreachable/bg1-unpatched-world-map.png) | Plain Baldur's Gate: the map still places the party at the Carnival |
| [bg1-patched-world-map.png](world-map-unreachable/bg1-patched-world-map.png) | Plain Baldur's Gate with the patch: the map places the party in AR3500 |

## petrified-statue-removed

The BGT area script creates Branwen as a statue in the Carnival (AR3800). GemRB deleted her when the area was unloaded. Except where noted, the files show the same save and the same clicks into the tent AR3801 and out again, with GemRB at commit 7be01c551.

| File | Shows |
| --- | --- |
| [before-tent.png](petrified-statue-removed/before-tent.png) | The statue, to the right of the party, before entering the tent |
| [unpatched-after-tent.png](petrified-statue-removed/unpatched-after-tent.png) | Back outside: the statue is gone |
| [unpatched-tent-visit.mp4](petrified-statue-removed/unpatched-tent-visit.mp4) | The same visit, recorded |
| [patched-after-tent.png](petrified-statue-removed/patched-after-tent.png) | With the proposed patch, the statue is still there |
| [patched-tent-visit.mp4](petrified-statue-removed/patched-tent-visit.mp4) | The same visit with the patch, recorded |
| [patched-after-leaving-map.png](petrified-statue-removed/patched-after-leaving-map.png) | With the patch, after also travelling to AR3700 and back; GemRB at commit ca0f85f51 with other local fixes |

Game art in these captures belongs to its respective owners and is shown only to document bugs.
