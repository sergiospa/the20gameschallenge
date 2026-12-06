# Learning method

## Principle

AI accelerates practice. It does not replace understanding. For every feature we add, you should be able to point at the node tree and the script and say what each piece is for.

## Session loop (repeat for every feature)

1. **Goal** — one sentence (example: “Move the left paddle with W/S”).
2. **Concept** — 2–5 minutes of explanation (nodes, signals, physics, etc.).
3. **Predict** — you say what you expect to see when we run the game.
4. **Build** — smallest code/scene change that achieves the goal.
5. **Verify** — run in Godot; fix errors together.
6. **Name it** — you rephrase what we did in your own words (chat is enough).
7. **Check off** — update the Definition of Done checklist for that game.

## Working modes

### Hybrid (recommended)

I scaffold a tiny Godot project and we add Pong **feature by feature**, with explanations and mini-quizzes. You open the project locally, play, break things, and ask “why?”.

### Coach mode

I give you editor steps only. You create nodes yourself in Godot. Best if you want maximum hands-on clicking.

### Build + explain

I implement more of the game in the repo with heavy comments; you study, run, and we refactor or extend together. Faster, slightly easier to slip into copy-paste — we counteract with quizzes.

## Definition of Done ritual

A game is “done” only when:

- Every official checklist item works in Godot on your machine
- You can explain the main scripts without reading them line-by-line
- Notes exist under `docs/0N-game-name/` (even 5 bullet points is fine)

## Suggested first week focus (Pong)

1. Godot editor tour + empty scene
2. Paddle + input
3. Ball + walls (bounce)
4. Scoring + UI labels
5. Second paddle / controls
6. Stretch: AI, menu, sound (optional)
