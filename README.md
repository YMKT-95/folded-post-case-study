# Folded Post · The Late Letter

**[Play Chapter 1 in your browser](https://ymkt-95.github.io/folded-post-case-study/)** · Four crossings · No installation or sign-in

<details>
<summary>Scan to play on a phone</summary>

<img src="play.png" width="196" alt="QR code for the playable first chapter">

</details>

A postal worker crosses a paper town to deliver a letter that spent years in the lining of a mailbag. Each numbered tab turns a bridge. Sometimes the bridge is on the other side of the bay.

**Mobile browser puzzle · Cocos Creator 3.8.8 · TypeScript · Chapter 1 playable in English**

<p align="center">
  <img src="bridge.gif" width="33%" alt="At Old Pier, tapping the purple 3 on the right swings a distant bridge toward the Waystation">
  <img src="town.jpg" width="27%" alt="A red envelope marks Postal Landing on a coastal chart from the post office to the lighthouse">
  <img src="radio.jpg" width="33%" alt="The two sisters exchange a routine tide report over the radio">
</p>

*Watch the purple 3 on the right, then the bridge at the top. A white tap ring marks the input in this browser capture.*

## Playing on a phone

Hold your phone upright. Tap an island across a solid bridge to walk there. Stand on the island with a numbered tab, then tap the tab to turn its matching bridge. Dashed lines show where it could go.

**Hint** offers help in steps. **Undo** lets you experiment. Use the gear to change sound and motion. Progress stays in the current browser on this device.

## How do you teach a detour?

In the first crossing, the tab sits at the hinge. One tap turns the bridge toward the flag. In the second, the player must walk away from the flag, turn a distant bridge and retrace their steps. Matching numbers and a dotted line show which bridge will move. The player still has to work out how to get back to it.

For the fourth crossing we built two playable routes. Would asking the player to turn bridge 2 again feel repetitive? The project owner preferred the version with the extra turn in a phone playtest. The first turn creates a way back to the Waystation. The second opens the way to the lighthouse. We kept both turns and gave the player a fixed stone path for orientation.

| Crossing | What changes | Shortest solution |
| --- | --- | ---: |
| The First Fold | Turn a nearby bridge | 2 actions |
| The Other Way | Operate a bridge from another island | 6 actions |
| Not Just Yet | Plan the order of three switches | 14 actions |
| The Last Light | Reuse a bridge alongside a fixed path | 14 actions |

A breadth-first search checks the shortest routes over the worker’s location and bridge positions. A walk to an adjacent island and a turn each cost one action. Players can take as many detours as they like.

## What makes the long way worthwhile?

<p align="center">
  <img src="gate.jpg" width="30%" alt="The second crossing starts beside the striped Harbour Gate">
  <img src="gull.jpg" width="30%" alt="Two paper discs turn to join the wings of a gull on a postmark">
  <img src="keeper.jpg" width="30%" alt="The station keeper remembers a sketch from the bench at Old Pier">
</p>

An early playtest raised a useful possibility. A player exploring a route that leads away from the goal might reach Driftwood Cove. A torn ferry ticket now rewards that visit. It joins a gull postmark and a lighthouse sketch in the journal. Neither the puzzles nor the conversation at the Waystation are required to read the letters.

The local boards share five landmarks on one town map. In a phone playtest, the Postal Landing label sat halfway between a waysign and a red mail slot. Moving it directly above the slot gave players a landmark to look for when the third crossing begins. The map opens from any board and closes back to the same view.

At the lighthouse the player sets the reading pace. A sleeve wiping a fogged ferry window carries part of the story without another line of dialogue.

## When four stamps looked like three

<img src="stamps.jpg" width="185" align="right" alt="The journal after delivery, with postmarks 01 through 04 visible">

During an iPhone playtest a postmark disappeared from the journal. Starting over changed which one was missing. The empty space was a clue. The page had reserved room for four stamps, and the automated test counted four.

The journal used to reuse the same images that animated the arrival of each stamp. Simulating the loss of a hidden image reproduced the gap. Now the journal prints the seals and the text together. Only the incoming stamp gets its own animated layer.

The regression test checks the red ink in each slot on a browser screenshot. It caught all four reported gaps in the original phone captures. The revised build passed the same checks in Chrome and Mac WebKit, including a fresh game and a returning player’s save.

<br clear="right">

## Evidence and open questions

The M3.6.1 project passed 96 automated tests. Chrome touch simulations covered all four crossings, skip and replay, saved progress and the reduced-motion stills. The ending was checked at 320 × 568 and 390 × 699. These are browser viewport checks. The next test is to watch first-time players on phones. Can they predict which bridge will move at Old Pier? Do they recognise the place where the next crossing begins?

**Roles** · The project owner directed the game, reviewed the story and art, playtested on a phone and selected the final route. ChatGPT and Codex assisted with design, writing, implementation, artwork, sound, testing and documentation.

**Repository** · The case study and gameplay captures live here alongside the compiled Web Mobile game in `docs/`. The editable Creator project and development history remain private.
