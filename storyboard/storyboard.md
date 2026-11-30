# Storyboard

## Activity flow

```mermaid
flowchart TD
    A[Ready: body return marker, six shuffled flags] --> B[Choose a flag]
    B --> C[Tap a diagram region or drag the flag to it]
    C -->|Flag and next region both match| D[Animate flow to next route point]
    D --> E[Update route track, pin, fact and next-step prompt]
    E -->|More flags remain| B
    E -->|Six flags placed| F[Play full circulation animation]
    F --> G[Show continuous loop with Pause and Watch again]
    G -->|Restart| A
    C -->|No selection, wrong flag or wrong region| H[Keep route unchanged; show feedback]
    H -->|Second unsuccessful try at this step| I[Glow the next valid region]
    I --> B
    G --> J[Insights panel]
    J --> G
```

## Frame A — Ready activity

- **Layout:** one 16:9 activity view. The illustrated body and vessel diagram occupies the left side. The instruction and shuffled flag tray occupy the upper and middle right. A route track runs across the lower right. Restart is hidden until play begins; Insights and Help remain available.
- **Initial state:** the start marker indicates blood returning from the body with low oxygen. Six destination flags are shuffled. The active instruction asks the learner to pick a flag and place it in blood-flow order.
- **Learner action:** selects one flag by tap/click, or starts dragging it.
- **Expected response:** the selected flag is visibly marked and the available diagram regions are indicated. Selecting it again or pressing Escape clears the selection.

## Frame B — Flag selected

- **Layout:** same activity view; the selected flag is highlighted and drop regions respond to pointer/touch.
- **Learner action:** taps a diagram region or releases the dragged flag over one.
- **Expected response:** the system checks both the selected destination and the expected next route region. A valid match begins the corresponding flow transition. A mismatch follows Frame C.

## Frame C — Invalid action

- **Cases:** no flag selected; a later flag selected out of order; or the correct next flag placed on the wrong region.
- **Expected response:** route progress and animation position do not advance. For an out-of-order flag, it returns to the tray and selection clears. For the correct flag on the wrong region, it remains selected so the learner can try another region. With no selected flag, explain that a flag must be chosen first. After two unsuccessful attempts for the current route step, highlight the valid next region and explain the cue.
- **Animation:** briefly show error feedback on the attempted item/region. Do not advance the blood-flow animation.

## Frame D — Correct placement

- **Learner action:** places the correct next flag on its matching region.
- **Expected response:** remove that flag from the tray, clear selection and error count, animate the blood to the region, reveal a numbered pin, advance the route track, show the location name and a short learning fact, then prompt for the next destination.
- **Animation trigger:** start the appropriate segment of `circulation.json` only after the placement validates. Pause at the next destination until the following correct placement.
- **Oxygen change:** at the lungs, update the visual route from low-oxygen blue to oxygen-rich red and explain the exchange.

## Frame E — Route complete

- **Entry:** all six destination flags have been placed correctly.
- **Expected response:** show completion feedback and play the full route animation in `circulation.json`; run `loop-circulation.json` for the continuous blood-cell loop. Lock flag-placement input during this playback.
- **Controls:** Pause toggles to Play and resumes from the same point. Watch again restarts the full guided run. Restart clears the current route and returns to Frame A with a newly shuffled tray.

## Frame F — Insights

- **Entry:** learner activates Insights.
- **Expected response:** show a modal summary of the route and oxygen exchange. Close button, Escape or backdrop dismissal closes it; return focus to the control that opened it. Opening Insights does not reset or advance activity state.

## Navigation and reset

There is one activity screen and one Insights modal. Help may show the supplied guidance art as a short overlay. Restart is available after the first placement and from the completed state. Reset clears selection, errors, placed pins, facts, route progress, pending timers and both animations before reshuffling the flags.
