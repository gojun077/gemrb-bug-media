# GemRB bug report media

Screenshots and recordings for bug reports I file with [GemRB](https://github.com/gemrb/gemrb), the open source engine for Infinity Engine games. Each folder belongs to one bug.

Please keep existing files in place under the same names: the reports link to them.

| Folder | Bug | Report |
| --- | --- | --- |
| [world-map-unreachable](world-map-unreachable) | Baldur's Gate Trilogy: every world map location is unreachable after a scripted area move | [gemrb/gemrb#2705](https://github.com/gemrb/gemrb/issues/2705) |

## world-map-unreachable

All four files show the same save, made in AR6600, and the same click on the north exit. GemRB is at commit ca0f85f51.

| File | Shows |
| --- | --- |
| [unpatched-world-map.png](world-map-unreachable/unpatched-world-map.png) | The world map opens in the wrong place, with every location blue |
| [unpatched-north-exit.mp4](world-map-unreachable/unpatched-north-exit.mp4) | The same, recorded from the click on the exit |
| [patched-world-map.png](world-map-unreachable/patched-world-map.png) | With the proposed patch, the map opens at the party's position |
| [patched-north-exit.mp4](world-map-unreachable/patched-north-exit.mp4) | With the patch, the party travels on to AR6900 |

Game art in these captures belongs to its respective owners and is shown only to document bugs.
