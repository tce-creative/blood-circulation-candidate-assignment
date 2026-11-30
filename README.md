# Blood Circulation Candidate Assessment

Recreate an interactive blood-circulation learning activity from the supplied storyboard, functional specification and Graphics-team assets. This assessment is based on an existing Tata ClassEdge Science widget. It tests implementation of ordered input, validation, dynamic feedback, state changes and designer-provided Lottie animations.

Candidates receive only these candidate-facing materials:

- `Candidate_Assignment.docx`
- `storyboard/storyboard.md`
- `docs/functional-specification.md`
- `docs/asset-inventory.md`
- `assets/images/`, `assets/animations/` and `assets/fonts/`

The `internal/` folder is for hiring staff. Do not distribute it to candidates. No production widget HTML, CSS or application JavaScript is included. The Lottie renderer in `assets/animations/lottie.js` is a supplied runtime library; the widget behavior remains for the candidate to implement.

## Assignment at a glance

Build a single-screen activity in which learners place six shuffled flags in the order blood travels: right atrium, right ventricle, lungs, left atrium, left ventricle, and body. Learners can select a flag and tap a diagram region, or drag a flag to a region. A placement is accepted only when both the flag and target region match the next route step.

Correct placement advances the route, updates the progress display, reveals a short fact and plays the corresponding supplied blood-flow animation segment. Incorrect placements show useful feedback and, after repeated errors, reveal the next target. After all six flags are placed, play the full circulation animation and continuous blood-cell loop with play/pause and replay controls. Restart returns the activity to its initial state.

See the DOCX for the two-day timeline and candidate deliverables. The functional specification is authoritative for detailed behavior and validation cases.

## Assets

The image files are unchanged copies of supplied graphics for the body diagram, layout, locations, route steps, background and supporting artwork. The two standalone Lottie JSON files are designer-exported animations. Their image assets are embedded in the JSON; there are no external image files referenced by either composition. Preserve filenames and contents.

Use the included Lottie renderer to load the JSON files by path. Because a Lottie path is loaded as a local request, run your implementation from a local HTTP server rather than opening the page from `file://`. No external network service is required. Full asset purposes and source paths are listed in `docs/asset-inventory.md`.

## Suggested local setup

Create your own implementation files, for example `src/index.html`, `src/css/style.css` and `src/js/app.js`. From the repository root, run:

```sh
python3 -m http.server 8000
```

Open your implementation page in the browser, for example `http://localhost:8000/src/`. Stop the server with Ctrl+C. The implementation files are intentionally not supplied.

## Submission

Within two calendar days, submit:

1. A fully working widget and complete source code.
2. A short screen recording showing selection/tap, drag and drop, correct and incorrect feedback, animation playback, pause/replay and restart.
3. A brief explanation of the sequence validation, state changes, error handling and animation integration.
4. A note identifying the supplied assets and explaining how the JSON animations are loaded and synchronized with the route.
5. The AI tools and representative prompts used, including what you verified or changed.
6. A GitHub repository URL with your implementation and commit history. Share your own repository URL with the recruiter through the same email or conversation that provided the assignment.

Do not submit or publish credentials, API keys, or personal information.
