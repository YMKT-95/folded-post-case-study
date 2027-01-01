# Folded Post · The Late Letter

**[Play Chapter 1 in your browser](https://ymkt-95.github.io/folded-post-case-study/)** · No sign-in to play · [Public feedback on GitHub](https://github.com/YMKT-95/folded-post-case-study/issues/new?title=%5BPlaytest%5D%20Chapter%201&body=Where%20were%20you%20in%20the%20game%3F%0A%0AWhat%20stood%20out%20or%20felt%20unclear%3F%0A%0A)

<details>
<summary>Scan to play on a phone</summary>

<img src="play.png" width="196" alt="QR code for the playable first chapter">

</details>

A postal worker crosses a paper town to deliver a letter that spent years in the lining of a mailbag. Each numbered tab turns a bridge. Sometimes the bridge is on the other side of the bay.

**AI-assisted game development & UX design** · Mobile web · Cocos Creator 3.8.8 · TypeScript · Playable in English

<p align="center">
  <img src="bridge.gif" width="33%" alt="At Old Pier, tapping the purple 3 on the right swings a distant bridge toward the Waystation">
  <img src="town.jpg" width="27%" alt="A red envelope marks Postal Landing on a coastal chart from the post office to the lighthouse">
  <img src="radio.jpg" width="33%" alt="The two sisters exchange a routine tide report over the radio">
</p>

*Watch the purple 3 on the right, then the bridge at the top. A white tap ring marks the input in this browser capture.*

<a name="my-role-as-a-graduate-developer"></a>

## My contribution

I defined the gameplay requirements, made the final design decisions and playtested successive builds on my iPhone. My feedback described what I expected, what happened and what I wanted to change.

- **Puzzle design.** I compared two playable versions of the final crossing to see whether turning bridge 2 twice would feel repetitive. I kept both turns because the first creates a way back to the Waystation and the second opens the route to the lighthouse.
- **Mobile UX.** The first three boards felt disconnected. I asked for a shared town map, then flagged a label that could refer to either of two islands. I kept route lines in an optional walk review so the overview stayed legible.
- **Scope and pacing.** I capped the Waystation conversation at eight exchanges to keep the player in control. I also questioned why two sisters who spoke every day had never discussed the missing letter. Their routine radio calls became a way to show them avoiding the subject.
- **Playtesting and bug reporting.** I compared an existing save with a fresh game and captured the [missing postmarks](#when-four-stamps-looked-like-three) after each crossing. The screenshots showed that the gap moved between runs.

## AI-assisted development

OpenAI Codex wrote most of the game’s TypeScript code and the automated tests. I used ChatGPT and Codex to explore story ideas, create art and audio, and prepare the browser release.

For example, on my first attempt to zoom out, the minus button looked active but did nothing. I asked Codex to make both limits clear. At the original scale, the minus button should look disabled. At maximum zoom, the plus button should do the same. I checked the revised controls on my phone.

I wanted players to try the game from a link while keeping the editable Creator project private. This separate repository serves the compiled game through GitHub Pages. The browser scripts and media are public.

## Playing on a phone

Hold your phone upright. Tap an island across a solid bridge to walk there. Stand on the island with a numbered tab, then tap the tab to turn its matching bridge. Dashed lines show where it could go.

**Hint** offers help in steps. **Undo** lets you experiment. Use the gear to change sound and motion. Progress stays in the current browser on this device.

## How do you teach a detour?

In the first crossing, the tab sits at the hinge. One tap turns the bridge toward the flag. In the second, the player must walk away from the flag, turn a distant bridge and retrace their steps. Matching numbers and a dotted line show which bridge will move. The player still has to work out how to get back to it.

In the fourth crossing, a fixed stone path gives the player a landmark while the bridges change around it.

| Crossing | What changes | Shortest solution |
| --- | --- | ---: |
| The First Fold | Turn a nearby bridge | 2 actions |
| The Other Way | Operate a bridge from another island | 6 actions |
| Not Just Yet | Plan the order of three switches | 14 actions |
| The Last Light | Reuse a bridge alongside a fixed path | 14 actions |

The solver treats each combination of location and bridge positions as a state. Walking to an adjacent island and turning a bridge each cost one action, so a breadth-first search finds the shortest solution. Levels 3 and 4 both take 14 actions. In Level 3 the challenge is choosing which switch to use next. In Level 4 it’s recognising when to return to a switch you’ve already used.

## What makes the long way worthwhile?

<p align="center">
  <img src="gate.jpg" width="30%" alt="The second crossing starts beside the striped Harbour Gate">
  <img src="gull.jpg" width="30%" alt="Two paper discs turn to join the wings of a gull on a postmark">
  <img src="keeper.jpg" width="30%" alt="The station keeper remembers a sketch from the bench at Old Pier">
</p>

Walking away from the flag can take a player to Driftwood Cove. A torn ferry ticket rewards that visit. It joins a gull postmark and a lighthouse sketch in the journal. Neither the puzzles nor the conversation at the Waystation are required to read the letters.

On the first town map, the Postal Landing label sat halfway between a waysign and a red mail slot. I could read it as the name of either island. The label now points directly at the slot, the same one waiting beside the postal worker at the start of Level 3.

At the lighthouse the player sets the reading pace. A sleeve wiping a fogged ferry window carries part of the story without another line of dialogue.

## When four stamps looked like three

<img src="stamps.jpg" width="185" align="right" alt="The journal after delivery, with postmarks 01 through 04 visible">

After I finished the chapter on my iPhone, the journal showed 02, 03 and 04. I started a new game and checked after each crossing. This time 02 was missing from the second crossing onwards. I sent Codex four screenshots showing exactly which slot was empty each time.

The existing test counted four stamps even when only three were visible. Codex reproduced the gap by simulating the loss of a hidden image shared with the arrival animation, then changed the journal to print the seals and text together. Only the incoming stamp gets its own animated layer.

The new Playwright regression test checks for red ink in each slot. It caught the gap in all four of my original screenshots. The revised build passed the visual checks in Chrome and Mac WebKit with both a fresh game and a returning player’s save.

<br clear="right">

## Verification and playtest questions

The project passed 96 automated tests. Browser checks covered all four crossings, saved progress, skipping and replaying the ending, and reduced motion. The feedback flow was checked at 320 × 568 and 390 × 699, including the fallback when clipboard access is blocked.

**Trying it for the first time?** At Old Pier, which bridge did you expect the purple tab to move? Was there a point where the route stopped making sense?

Open **Settings → Feedback** during play or **Give feedback** after the ending. You can review a draft before posting a public [GitHub issue](https://github.com/YMKT-95/folded-post-case-study/issues/new?title=%5BPlaytest%5D%20Chapter%201). Without a GitHub account, copy your note or use Share on supported devices to send it back to whoever invited you.
