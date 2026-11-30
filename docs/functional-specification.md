# Functional Specification — Blood Circulation

## Purpose and scope

Build an interactive Science activity that teaches the route blood follows through the body, heart and lungs. The candidate implements the interface and all widget logic using the supplied storyboard and Graphics-team assets. This is a one-screen activity plus an Insights modal; no additional lesson authoring system is required.

## Route and learning content

The starting point is blood returning from the body with low oxygen. The six shuffled destination flags must be placed in this order:

| Route step | Flag label | Correct diagram target | Learning point |
|---:|---|---|---|
| Start | Blood vessels from the body | Start marker on the body | Blood has given oxygen to the body. |
| 1 | Right atrium | Upper right-side chamber of the heart | Blood enters the heart here. |
| 2 | Right ventricle | Lower right-side chamber of the heart | This chamber pumps blood to the lungs. |
| 3 | Lungs | Lungs | Blood takes in oxygen and releases carbon dioxide. Change the route color from blue to red here. |
| 4 | Left atrium | Upper left-side chamber of the heart | Oxygen-rich blood returns to the heart here. |
| 5 | Left ventricle | Lower left-side chamber of the heart | This chamber pumps blood out to the body. |
| 6 | Blood vessels to the body | Body | Oxygen-rich blood reaches the body; the route begins again. |

The start marker is already present at initialization and is not one of the six shuffled flags. The body region is used for both the start and final destination; the current expected flag disambiguates the action.

## Interaction rules

1. Randomize the order of the six flags when a new activity starts and on restart. Do not change the required route order.
2. A learner may select a flag and tap a diagram region, or drag a flag to a region. Support mouse, touch and keyboard operation.
3. Accept a placement only when both conditions are true: the selected flag is the next required route destination, and the selected diagram region is that destination’s correct target.
4. On a valid placement, remove the flag from the tray, clear selection and the current step’s error count, advance exactly one route step, show the pin/track update and learning fact, and play the matching animation segment.
5. On an out-of-order flag, show corrective feedback, clear its selection and leave it in the tray. Do not advance route state or animation.
6. On the correct next flag at the wrong region, show a location hint and leave that flag selected for another attempt. Do not advance.
7. If a diagram region is activated without a selected flag, explain that the learner must choose a flag first. Do not advance.
8. After two unsuccessful placements for the current route step, highlight the correct target and explain what the highlight means. A correct placement clears the hint and error count.
9. While a validated transition animation is in progress, ignore additional placement input to prevent duplicate progress. A reset must invalidate any pending animation completion or delayed callback.
10. When six destinations are placed, show completion feedback and automatically begin the full-route playback. During full playback, disable placement input and provide Pause/Play, Watch again, Restart, Insights and Help as appropriate.

## State and dynamic display

Maintain these conceptual values in the candidate’s own design: expected route step (0–6), selected flag (or none), incorrect-attempt count for the current step, placed flags, transition-in-progress, full-playback state and modal visibility. These names are descriptive only; candidates choose their implementation structure.

- Progress must be derived from the number of correctly placed flags: 0 of 6 through 6 of 6. Do not count an attempted or invalid placement.
- The tray removes only successfully placed flags. Incorrect flags remain available.
- Each accepted step updates its pin, route track, location label/fact and next-step prompt.
- At the lungs, switch to the oxygen-rich route appearance and show the oxygen-exchange fact.
- The final body placement changes the activity to the full-route completion state.

## Animation integration and controls

The supplied `circulation.json` is the designed blood-flow animation. Play its route segment when a placement is accepted, then hold at the next route region until the next valid placement. Once all six flags are placed, play the complete route and synchronize stage highlights/captions to the visible route progression.

The supplied `loop-circulation.json` provides the continuous blood-cell motion during the full-route run. Pause must stop both relevant animations without losing the current point. Play resumes; Watch again restarts the guided full route. Restart stops animations, clears pending work and restores the initial activity state. Respect reduced-motion preferences with a non-moving but understandable stage-by-stage progression.

Both JSON files are designer-exported Lottie/Bodymovin assets. Do not edit, re-export or recreate them. The supplied Lottie renderer is provided only to load the animation assets; candidates implement all sequencing and interaction logic. The JSON compositions include their image assets internally.

## Feedback and validation cases

The implementation must demonstrate the following outcomes:

| User action | Required result |
|---|---|
| Select a flag | Visually mark it selected and expose valid drop/tap targets. |
| Select the same flag again or press Escape | Clear the selection; no route change. |
| Tap a region with no flag selected | Explain the expected action; no route change. |
| Place a later flag before the next flag | Corrective order feedback; return it to the tray; no route/animation advance. |
| Place the expected flag at a different region | Explain the correct location; keep the flag selected; no advance. |
| Make two unsuccessful attempts at a step | Highlight the next correct region and announce the hint. |
| Place the expected flag at the correct region | Advance once, update pin/track/fact, and play that flow segment. |
| Try another input while a segment is running | Ignore it or queue safely; never double-advance. |
| Place all six flags | Complete the route and start full-route and loop animation playback. |
| Pause during the full run | Freeze both animations and stage information; resume from the same point. |
| Restart during a transition or full run | Stop/invalidate previous work, clear state and return to a fresh shuffled activity. |
| Open/close Insights | Show route summary; return to the activity without changing its state. |

## Layout, accessibility and compatibility

- Use the supplied activity layout as the visual guide. Keep the diagram, tray, feedback, track and controls legible at desktop and 1280×720 presentation sizes.
- Use semantic controls with visible focus and keyboard activation. Announce feedback, progress and animation-stage changes through an appropriate live region.
- Drop/tap targets must be large enough for touch use. Support both the select-then-tap sequence and drag-and-drop.
- Keep all dependencies and assets local. Run through a local HTTP server because Lottie’s JSON path uses a browser request and may not work from `file://`.
- State actual browser/WebView versions and devices tested. Do not describe desktop emulation as physical IFP verification.
