# GemRB bug report media

Screenshots and recordings for bug reports I file with [GemRB](https://github.com/gemrb/gemrb), the open source engine for Infinity Engine games. Each folder belongs to one bug.

Please keep existing files in place under the same names: the reports link to them.

| Folder | Bug | Report |
| --- | --- | --- |
| [world-map-unreachable](world-map-unreachable) | Baldur's Gate Trilogy: every world map location is unreachable after a scripted area move | [gemrb/gemrb#2705](https://github.com/gemrb/gemrb/issues/2705), fix in [#2707](https://github.com/gemrb/gemrb/pull/2707) |
| [petrified-statue-removed](petrified-statue-removed) | Baldur's Gate Trilogy: Branwen's statue disappears from the Nashkel Carnival after leaving the area | [gemrb/gemrb#2709](https://github.com/gemrb/gemrb/issues/2709), fix in [#2708](https://github.com/gemrb/gemrb/pull/2708) |
| [ambush-one-way-route](ambush-one-way-route) | Baldur's Gate and Baldur's Gate Trilogy: wrong world map position or travel time after an ambush | [gemrb/gemrb#2710](https://github.com/gemrb/gemrb/issues/2710), fix in [#2711](https://github.com/gemrb/gemrb/pull/2711) |
| [portrait-column](portrait-column) | Baldur's Gate and Baldur's Gate Trilogy: portraits cut off, overlapping or left behind in parties of 7 to 10 | [gemrb/gemrb#2712](https://github.com/gemrb/gemrb/issues/2712), fix in [#2713](https://github.com/gemrb/gemrb/pull/2713) |
| [companion-dialogue](companion-dialogue) | Baldur's Gate II and Baldur's Gate Trilogy: a character who starts a dialogue with a non-party character has their line given to the other one | [gemrb/gemrb#2714](https://github.com/gemrb/gemrb/issues/2714), fix in [#2715](https://github.com/gemrb/gemrb/pull/2715) |
| [see-dead-named-actor](see-dead-named-actor) | Baldur's Gate Trilogy with BG1 Unfinished Business: `See("ScriptName")` ignores named dead/corpse actors (`DLOSTKAG` in Kagain's caravan quest) | [gemrb/gemrb#2723](https://github.com/gemrb/gemrb/issues/2723), fix in [#2724](https://github.com/gemrb/gemrb/pull/2724) |
| [portrait-column-snap](portrait-column-snap) | Baldur's Gate Trilogy: with 9 or 10 members, the last portraits are off the screen next to an open store or inventory | [gemrb/gemrb#2725](https://github.com/gemrb/gemrb/issues/2725), fix in [#2726](https://github.com/gemrb/gemrb/pull/2726) |
| [party-reform](party-reform) | Baldur's Gate and Baldur's Gate Trilogy: the "Remove party members" window hides members of bigger parties, and the party limit stays off after it was shown | [gemrb/gemrb#2728](https://github.com/gemrb/gemrb/issues/2728), fix in [#2729](https://github.com/gemrb/gemrb/pull/2729); [gemrb/gemrb#2727](https://github.com/gemrb/gemrb/issues/2727), fix in [#2730](https://github.com/gemrb/gemrb/pull/2730) |
| [tenya-hostile-after-plea](tenya-hostile-after-plea) | Baldur's Gate and Baldur's Gate Trilogy: Tenya turns hostile again after her plea is accepted if a spell is still in flight | [gemrb/gemrb#2751](https://github.com/gemrb/gemrb/issues/2751), BGT workaround in [#2752](https://github.com/gemrb/gemrb/pull/2752) |
| [bcs-blank-line](bcs-blank-line) | Baldur's Gate Trilogy: scripts are cut off at a blank line, so the gnolls around Drizzt never fight back | [gemrb/gemrb#2757](https://github.com/gemrb/gemrb/issues/2757), fix in [#2758](https://github.com/gemrb/gemrb/pull/2758) |
| [store-buyer-icon](store-buyer-icon) | Baldur's Gate II and Baldur's Gate Trilogy: the "S" in the store window marks the wrong party member | [gemrb/gemrb#2760](https://github.com/gemrb/gemrb/issues/2760), fix in [#2761](https://github.com/gemrb/gemrb/pull/2761) |
| [petrified-kill](petrified-kill) | Baldur's Gate Trilogy: a petrified creature that was killed is back after an area change (skeleton in Durlag's Tower) | [gemrb/gemrb#2765](https://github.com/gemrb/gemrb/issues/2765), fix in [#2766](https://github.com/gemrb/gemrb/pull/2766) |
| [stuck-after-escape](stuck-after-escape) | Baldur's Gate Trilogy: a creature that is leaving gets stuck if the party changes area first (Ike at Durlag's Tower) | [gemrb/gemrb#2767](https://github.com/gemrb/gemrb/issues/2767), fix in [#2768](https://github.com/gemrb/gemrb/pull/2768) |
| [bcs-empty-condition](bcs-empty-condition) | Classic Baldur's Gate II: does a script block without triggers run? | [gemrb/gemrb#2769](https://github.com/gemrb/gemrb/pull/2769) |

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

## ambush-one-way-route

The world map opened from an ambush area. The saves are copies with the ambush chance raised so that it always happens. GemRB is at commit 7be01c551, with and without the proposed patch.

| File | Shows |
| --- | --- |
| [bg1-unpatched-after-ambush.png](ambush-one-way-route/bg1-unpatched-after-ambush.png) | Plain Baldur's Gate, ambushed between Nashkel and the mines: the party is shown at AR5500, which is marked visited |
| [bg1-patched-after-ambush.png](ambush-one-way-route/bg1-patched-after-ambush.png) | The same with the patch: AR5500 stays hidden, and the mines can be reached |
| [bg1-patched-at-mines.png](ambush-one-way-route/bg1-patched-at-mines.png) | With the patch, after travelling on to the mines |
| [bgt-before-travel.png](ambush-one-way-route/bgt-before-travel.png) | Baldur's Gate Trilogy: the map at Firewine Bridge, before travelling to Ulcaster |
| [bgt-unpatched-after-ambush.png](ambush-one-way-route/bgt-unpatched-after-ambush.png) | Ambushed on the way: the party is shown at AR4600, south-east of the Nashkel Mines |
| [bgt-patched-after-ambush.png](ambush-one-way-route/bgt-patched-after-ambush.png) | The same with the patch: the map opens between the two places |
| [bgt-two-way-unpatched-24-hours.png](ambush-one-way-route/bgt-two-way-unpatched-24-hours.png) | Firewine Bridge to AR3300, a 16 hour trip, ambushed halfway: 24 hours left |
| [bgt-two-way-patched-8-hours.png](ambush-one-way-route/bgt-two-way-patched-8-hours.png) | The same with the patch: 8 hours left |

## portrait-column

The portrait column with `MaxPartySize=10`. GemRB is at commit 7be01c551, with and without the proposed patch. The empty frame in the Baldur's Gate Trilogy pictures belongs to a companion without a portrait.

| File | Shows |
| --- | --- |
| [bgt-unpatched-10-members.png](portrait-column/bgt-unpatched-10-members.png) | Baldur's Gate Trilogy at 1280x800, a save with 10 members just loaded: the ninth portrait is cut off, the tenth is missing |
| [bgt-patched-10-members.png](portrait-column/bgt-patched-10-members.png) | The same with the patch |
| [bgt-unpatched-10-to-6.png](portrait-column/bgt-unpatched-10-to-6.png) | The column with 10, 9, 8, 7 and 6 members, as four leave |
| [bgt-patched-10-to-6.png](portrait-column/bgt-patched-10-to-6.png) | The same with the patch |
| [bg1-unpatched-6-to-10-to-6.png](portrait-column/bg1-unpatched-6-to-10-to-6.png) | Plain Baldur's Gate at 1280x800, with 6, 7, 8, 9, 10, 9, 8, 7 and 6 members |
| [bg1-patched-6-to-10-to-6.png](portrait-column/bg1-patched-6-to-10-to-6.png) | The same with the patch |
| [bgt-800x600-unpatched.png](portrait-column/bgt-800x600-unpatched.png) | Baldur's Gate Trilogy at 800x600: 10 members, 7 members after three left, and 7 members after reopening the portrait window |
| [bgt-800x600-patched.png](portrait-column/bgt-800x600-patched.png) | The same with the patch |

## companion-dialogue

`StartDialogueNoSet` between two characters when the target is not in the party. GemRB is at commit 3635a2b7d, with and without the proposed patch.

| File | Shows |
| --- | --- |
| [bg2-unpatched-minsc-to-jaheira.png](companion-dialogue/bg2-unpatched-minsc-to-jaheira.png) | Unmodded Baldur's Gate II, opening dungeon: Minsc talks to Jaheira, and his line is shown as hers |
| [bg2-patched-minsc-to-jaheira.png](companion-dialogue/bg2-patched-minsc-to-jaheira.png) | The same with the patch: the line is Minsc's |
| [bgt-unpatched-minsc-to-billy.png](companion-dialogue/bgt-unpatched-minsc-to-billy.png) | Baldur's Gate Trilogy with Unfinished Business, AR0300: Minsc talks to Billy; the wrong line plays, as Billy's |
| [bgt-unpatched-minsc-to-billy.mp4](companion-dialogue/bgt-unpatched-minsc-to-billy.mp4) | The same, recorded. Billy stays and the quest stops |
| [bgt-patched-minsc-to-billy.png](companion-dialogue/bgt-patched-minsc-to-billy.png) | With the patch: the right line, from Minsc |
| [bgt-patched-minsc-to-billy.mp4](companion-dialogue/bgt-patched-minsc-to-billy.mp4) | The same, recorded. Billy runs into the tavern |
| [bgt-patched-quest-continues.png](companion-dialogue/bgt-patched-quest-continues.png) | With the patch, inside the tavern: the quest continues |
| [bg2-save-minsc-and-jaheira.zip](companion-dialogue/bg2-save-minsc-and-jaheira.zip) | GemRB save for unmodded Baldur's Gate II with Throne of Bhaal, in the opening dungeon |
| [bgt-unfinished-business-save-before-billy.zip](companion-dialogue/bgt-unfinished-business-save-before-billy.zip) | GemRB save just before Billy. It needs Baldur's Gate Trilogy and Unfinished Business to load |

## see-dead-named-actor

`See("DLOSTKAG")` in `KAGAIN.BCS` on Coast Way (`AR6900`) for BG1 Unfinished Business v17.1 Component 4 (*Finishable Kagain Caravan Quest*). GemRB is at commit `92567ea09` (`peter-bgt-playthrough`, matching upstream PR branch `b5b96482a` off `113346e1a`), with and without the proposed patch.

| File | Shows |
| --- | --- |
| [bgt-unpatched-kagain-at-corpse.png](see-dead-named-actor/bgt-unpatched-kagain-at-corpse.png) | Unpatched BGT: Kagain stands directly on Eddard Silvershield's corpse at `(3849, 2581)`; `KAGAINCARAVAN` stays `2` and no dialogue opens |
| [bgt-unpatched-kagain-at-corpse.mp4](see-dead-named-actor/bgt-unpatched-kagain-at-corpse.mp4) | The same, recorded |
| [bgt-patched-kagain-dialogue.png](see-dead-named-actor/bgt-patched-kagain-dialogue.png) | With the proposed patch: Kagain automatically starts `KAGAIJ.DLG` state 0 upon approaching the corpse |
| [bgt-patched-kagain-dialogue.mp4](see-dead-named-actor/bgt-patched-kagain-dialogue.mp4) | The same, recorded through reply 2 and journal update |
| [bgt-patched-kagain-journal.png](see-dead-named-actor/bgt-patched-kagain-journal.png) | With the patch, after reply 2: `KAGAINCARAVAN` is `4` and the journal updates |
| [bgt-unfinished-business-save-kagain-caravan.zip](see-dead-named-actor/bgt-unfinished-business-save-kagain-caravan.zip) | GemRB save in `AR6900` near the wrecked wagons (`000000020-kagain-quest-bug-gemrb`). It needs BGT, BG1 Unfinished Business v17.1, and 10pp (`MaxPartySize=10`) to load |

## portrait-column-snap

The portrait column next to an open window, with `MaxPartySize=10` and "Snap portrait window to top window" enabled. Baldur's Gate Trilogy at 1280x800, GemRB at commit 113346e1a: without the proposed patch on the left, with it on the right. The empty frame belongs to a companion without a portrait.

| File | Shows |
| --- | --- |
| [bgt-store-10-members.png](portrait-column-snap/bgt-store-10-members.png) | Store, 10 members: the ninth portrait is cut off and the tenth is missing without the patch |
| [bgt-store-9-members.png](portrait-column-snap/bgt-store-9-members.png) | Store, 9 members: the ninth portrait is cut off without the patch |
| [bgt-inventory-10-members.png](portrait-column-snap/bgt-inventory-10-members.png) | Inventory, 10 members: the ninth portrait is cut off and the tenth is missing without the patch |

## party-reform

The "Remove party members" window at 1280x800, GemRB at commit 113346e1a, without and with the proposed patches. BG1 is unmodded; BGT is Baldur's Gate Trilogy.

| File | Shows |
| --- | --- |
| [limit-seventh-joins-again.png](party-reform/limit-seventh-joins-again.png) | BG1, default limit of 6, after a removal and another character joining as seventh: the window stays closed without the patch (left) and opens again with it (right) |
| [bg1-reform-8-members.png](party-reform/bg1-reform-8-members.png) | BG1, 8 members, limit 6: the eighth is missing without the patch (left) |
| [bg1-reform-11-members.png](party-reform/bg1-reform-11-members.png) | BG1, 11 members, limit 10: only 7 are shown without the patch (left) |
| [bgt-reform-10-members.png](party-reform/bgt-reform-10-members.png) | BGT, 10 members, limit 10: two portraits are under the buttons without the patch (top) |
| [bgt-reform-11-members.png](party-reform/bgt-reform-11-members.png) | BGT, 11 members, limit 10: only 7 are shown without the patch (top) |

## tenya-hostile-after-plea

Two mages cast Magic Missile at Tenya. The first spell makes her plead; the second is still in the air when the party accepts. Unmodded Baldur's Gate with Tales of the Sword Coast, GemRB at commit 874bf8de6. The spells were ordered from the console.

| File | Shows |
| --- | --- |
| [bg1-tenya-hostile-again.mp4](tenya-hostile-after-plea/bg1-tenya-hostile-again.mp4) | The whole fight, recorded |
| [bg1-tenya-hostile-again.gif](tenya-hostile-after-plea/bg1-tenya-hostile-again.gif) | The same, shortened |
| [bg1-1-plea-missile-in-flight.png](tenya-hostile-after-plea/bg1-1-plea-missile-in-flight.png) | She pleads while the second missiles hang in the air |
| [bg1-2-neutral-missile-hits.png](tenya-hostile-after-plea/bg1-2-neutral-missile-hits.png) | After accepting, she is neutral when they hit |
| [bg1-3-hostile-again.png](tenya-hostile-after-plea/bg1-3-hostile-again.png) | Seconds later she attacks |
| [bg1-save-before-tenya.zip](tenya-hostile-after-plea/bg1-save-before-tenya.zip) | GemRB save for unmodded Baldur's Gate with Tales of the Sword Coast: a test party next to Tenya |
| [bgt-first-script-and-new-script.png](tenya-hostile-after-plea/bgt-first-script-and-new-script.png) | Baldur's Gate Trilogy, eight mages casting at once: with the first version of the script she is killed by late missiles after her plea is accepted (left); with the current one she lives and stays neutral (right) |
| [bgt-tenya.baf](tenya-hostile-after-plea/bgt-tenya.baf) | Workaround script for Baldur's Gate Trilogy, readable source |
| [bgt-tenya.bcs](tenya-hostile-after-plea/bgt-tenya.bcs) | The same, compiled. Copy it to the game's `override` folder as `tenya.bcs`. Tested only with Baldur's Gate Trilogy in GemRB |

## bcs-blank-line

Drizzt's fight in Baldur's Gate Trilogy v1.23.1 (AR3100), with its original `GNOLLDR.BCS`. Both runs use the same save and the same orders. GemRB is at commit 874bf8de6, without and with the proposed fix; only the core library differs. The moves and attacks were ordered by a script. The wolf is a random spawn and appeared in both runs.

| File | Shows |
| --- | --- |
| [bgt-side-by-side.gif](bcs-blank-line/bgt-side-by-side.gif) | The fight and Drizzt's reaction, without the fix on the left and with it on the right. Shortened |
| [bgt-side-by-side.mp4](bcs-blank-line/bgt-side-by-side.mp4) | The same in full resolution |
| [bgt-unpatched-drizzt-fight.mp4](bcs-blank-line/bgt-unpatched-drizzt-fight.mp4) | Without the fix, the whole encounter: the gnolls never attack |
| [bgt-patched-drizzt-fight.mp4](bcs-blank-line/bgt-patched-drizzt-fight.mp4) | With the fix, the whole encounter: the gnolls attack |
| [bgt-without-and-with-fix-fight.png](bcs-blank-line/bgt-without-and-with-fix-fight.png) | Early in the fight: the gnolls stand in their starting places without the fix (left) and close in on Drizzt with it (right) |
| [bgt-without-and-with-fix-drizzt-after.png](bcs-blank-line/bgt-without-and-with-fix-drizzt-after.png) | Drizzt after the fight: he says the party stayed out of it (left) or thanks it (right) |
| [bgt-unpatched-fight.png](bcs-blank-line/bgt-unpatched-fight.png), [bgt-unpatched-drizzt-after.png](bcs-blank-line/bgt-unpatched-drizzt-after.png) | The left halves on their own |
| [bgt-patched-fight.png](bcs-blank-line/bgt-patched-fight.png), [bgt-patched-drizzt-after.png](bcs-blank-line/bgt-patched-drizzt-after.png) | The right halves on their own |
| [bgt-save-before-drizzt.zip](bcs-blank-line/bgt-save-before-drizzt.zip) | GemRB save on AR3100, east of Drizzt. It was made with Baldur's Gate Trilogy, BG1 Unfinished Business v17.1 and 10 party members (`MaxPartySize=10`) |

## store-buyer-icon

Three store visits in Baldur's Gate Trilogy (AR6701, Thunderhammer Smithy), from the same save with the same clicks: Jun talks, Jun talks again, then Edwin talks. GemRB is at commit 0004dc348, with and without the proposed patch. The red boxes were added to show where the "S" is.

| File | Shows |
| --- | --- |
| [bgt-without-and-with-fix.png](store-buyer-icon/bgt-without-and-with-fix.png) | All three visits, without the fix (top) and with it (bottom) |
| [bgt-side-by-side.mp4](store-buyer-icon/bgt-side-by-side.mp4) | The three visits, without the fix on the left and with it on the right |
| [bgt-unpatched-three-visits.mp4](store-buyer-icon/bgt-unpatched-three-visits.mp4), [bgt-patched-three-visits.mp4](store-buyer-icon/bgt-patched-three-visits.mp4) | The two recordings on their own |
| [bgt-unpatched-first-visit.png](store-buyer-icon/bgt-unpatched-first-visit.png) | Without the fix: Jun (position 8) talked to the smith, but the "S" is on Kagain (position 1) |
| [bgt-patched-first-visit.png](store-buyer-icon/bgt-patched-first-visit.png) | With the fix: the "S" is on Jun |
| [bg2-without-and-with-fix.png](store-buyer-icon/bg2-without-and-with-fix.png) | Unmodded Baldur's Gate II: Imoen (position 2) talked to Ribald, without the fix (left) and with it (right) |
| [bgt-save-at-smithy.zip](store-buyer-icon/bgt-save-at-smithy.zip) | GemRB save in the smithy. It was made with Baldur's Gate Trilogy, BG1 Unfinished Business v17.1 and 10 party members (`MaxPartySize=10`) |

## petrified-kill

The petrified skeleton on the ground floor of Durlag's Tower (ARD002), killed with a Fireball. The party then leaves and comes back. GemRB is at commit 8634730de, with and without the proposed patch. A script moved the party and cast the spell. The red boxes were added.

| File | Shows |
| --- | --- |
| [without-and-with-fix.png](petrified-kill/without-and-with-fix.png) | Before the kill, and after returning without and with the fix |
| [side-by-side.mp4](petrified-kill/side-by-side.mp4) | The whole run, without the fix on the left and with it on the right |
| [unpatched.mp4](petrified-kill/unpatched.mp4), [patched.mp4](petrified-kill/patched.mp4) | The two recordings on their own |
| [bgt-save-petrified-skeleton.zip](petrified-kill/bgt-save-petrified-skeleton.zip) | GemRB save next to the skeleton. It was made with Baldur's Gate Trilogy, BG1 Unfinished Business v17.1 and 10 party members (`MaxPartySize=10`) |

## stuck-after-escape

Ike leaves the door of Durlag's Tower (ARD000), and the party enters before he is gone and comes back. GemRB is at commit 8634730de, with and without the proposed patch. In the recordings a script moved the party and gave Ike the last order of his speech. The red boxes were added.

| File | Shows |
| --- | --- |
| [without-and-with-fix.png](stuck-after-escape/without-and-with-fix.png) | The door after returning, without and with the fix |
| [side-by-side.mp4](stuck-after-escape/side-by-side.mp4) | The whole run, without the fix on the left and with it on the right |
| [unpatched.mp4](stuck-after-escape/unpatched.mp4), [patched.mp4](stuck-after-escape/patched.mp4) | The two recordings on their own |
| [bgt-save-with-ike.zip](stuck-after-escape/bgt-save-with-ike.zip) | GemRB save next to Ike, before his speech at the door. A script moved both there. It was made with Baldur's Gate Trilogy, BG1 Unfinished Business v17.1 and 10 party members (`MaxPartySize=10`) |

## bcs-empty-condition

Classic Baldur's Gate II: Throne of Bhaal (26498) under Wine. I isolated the last block of `KOBOLD.BCS`, keeping its `RandomWalk()` response intact. Each run starts from the same tutorial save (AR0015) and spawns the same neutral 24 HP kobold. Only the condition changes. The comparison shows the isolated block, not the full script.

| File | Shows |
| --- | --- |
| [side-by-side.mp4](bcs-empty-condition/side-by-side.mp4) | The green kobold walks with the original empty condition (left) and `True()` (middle), and stays put with `False()` (right) |
| [positions.png](bcs-empty-condition/positions.png) | The same three runs just after spawn and 6.5 seconds later |

Game art in these captures belongs to its respective owners and is shown only to document bugs.
