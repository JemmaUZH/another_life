# anotherlife

Anotherlife is a small life-design studio for possible selves.

It has two modes:

- **Target path** for users who already know the destination, such as NASA engineer or OpenAI researcher.
- **Odyssey** for users who feel unclear and need to answer life-design prompts before plans are generated.

Both modes produce three prototype lives with target signals, skill budgets, side projects, weekly quests, and progress tracking.

The first version is a single local HTML file:

- no build step
- no account
- localStorage persistence
- local model API settings
- direct model generation after the user enters their own API key
- progress tracking for each generated skill budget
- starter examples such as NASA engineer, OpenAI researcher, Buffett-style investor, and Musk-style builder

## Run

Open `index.html` in a browser, or serve it locally:

```sh
python3 -m http.server 8765
```

Then visit `http://127.0.0.1:8765/`.

## Product Shape

The app is not a productivity dashboard. It is a place to prototype a life before committing to it.

For current product decisions and next-step notes, see `docs/project-memory.md`.

Core loop:

1. Choose **Target path** or **Odyssey**.
2. For Target path, enter the known destination and current base.
3. For Odyssey, answer the six life-design prompts one at a time.
4. Generate three prototype lives.
5. Choose one path.
6. Log practice hours in the progress tracker.
7. Use weekly quests as experiments, not obligations.

## Model API

Open the **Model API** panel, enter a provider, endpoint, model, and API key, then generate from either mode. The app calls the user's API directly from the browser and turns the model JSON into the life-path workspace.

Built-in providers include OpenAI, DeepSeek, Anthropic, Google, and OpenAI-compatible endpoints.

If no key is present, the app stays in local demo mode.

The local mode is intentionally a sketch, not a model claim. It gives users immediate structure for any input. The model mode replaces that sketch with a generated plan from the user's own API.

For concrete targets such as NASA engineer or OpenAI researcher, the model prompt asks the user's model to infer target requirements from official career pages, job descriptions, internship paths, and public research signals. For abstract targets such as Buffett or Musk, it asks the model to translate the aspiration into trainable capabilities rather than personality imitation.

## Next Steps

- Add streaming responses and richer error recovery
- Import selected skill budgets into the original Skill Tracker
- Add energy tracking after each weekly quest
- Add a timeline view for 3-month, 1-year, and 3-year paths
- Add local-first encrypted storage before syncing any private life data
