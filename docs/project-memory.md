# Project Memory

## Current Product Direction

Anotherlife should feel calm, sparse, and intentional. The first screen should not look like a dashboard. It should open with a quiet breathing source and two clear paths:

1. **Target path** for users who already know what they want, such as NASA engineer, OpenAI researcher, Buffett-style investor, or Musk-style builder.
2. **Odyssey** for users who feel unclear and need a Stanford life-design style sequence of prompts before any plan is shown.

## Important UX Decisions

- Do not open directly into a generated path, even if localStorage has old plans.
- Do not show every feature at once.
- Model API settings should be available but secondary.
- Results should appear only after the user completes a flow.
- Progress tracking belongs after generation, attached to each skill budget.
- Users should see real progress through logged hours, like Skill Tracker.

## Generation Logic

For a concrete target, the model should first infer a target profile before prescribing practice.

Examples:

- NASA engineer: official career pages, USAJOBS-style role requirements, Pathways internships, eligibility gates, engineering education, CAD/simulation, hardware portfolio, documentation.
- OpenAI researcher: current careers signals, strong ML/software/systems ability, research taste, paper reproduction, publications/workshops/preprints, internships or lab experience, LLM/RL/evals/synthetic data when relevant.

For abstract aspirations such as Musk or Buffett, the model should not imitate the person. It should translate the aspiration into trainable capabilities, decision habits, portfolio evidence, and constraints.

## Odyssey Flow

Odyssey mode should be step-by-step. During answering, the page should remain mostly blank except for:

- the breathing source
- the current question
- the answer field
- next/back controls

The answers become structured prompt context for the model.

Current prompt categories:

- Energy map
- Workview
- Lifeview
- Curiosity
- Assets and constraints
- Unreasonable alternatives

## Near-Term Improvements

- Add a visible “saved plans” or “continue last plan” option without making it the default first screen.
- Improve the breathing source visual so it feels like a living wellspring, not decoration.
- Make progress logs more expressive: note field, date, delete/edit log.
- Add source links/citations when model output includes target research.
- Add a cleaner import/export backup story.
- Consider encrypted local storage before any sync.

