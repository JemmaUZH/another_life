# Product Notes

## Positioning

Anotherlife helps people explore possible selves through practice.

It borrows from life design ideas:

- possible selves
- odyssey planning
- prototyping before commitment
- energy tracking
- small experiments over grand declarations

## Design Principles

- Start with identity, not tasks.
- Turn identity into skills, projects, evidence, and weekly experiments.
- Protect constraints explicitly.
- Treat plans as prototypes.
- Make the output concrete enough to start this week.

## MVP Boundary

The first version should stay local and small.

In scope:

- target-path input
- step-by-step Odyssey input
- three generated paths
- skill-hour allocation
- side project suggestion
- weekly quests
- progress tracking
- local model API settings

Out of scope:

- accounts
- cloud sync
- social feed
- payments
- complicated calendar integrations

## API Key Handling

The prototype includes a local Model API settings panel. API keys should never be included in exported JSON or copied prompt payloads. If the user chooses to save a key, store it only in browser localStorage until encrypted local storage exists.

## Generation Behavior

When an API key is present, the Generate button should call the selected provider directly from the browser. When no API key is present, the same button should use the local demo generator. This keeps the product instantly usable while making the hosted version independent of our own backend keys.

DeepSeek should be treated as an OpenAI-compatible provider using `https://api.deepseek.com` as the default endpoint.

The first screen should be calm and sparse: two mode choices and a central breathing source. Odyssey mode should keep the page mostly blank while the user answers one question at a time. Results and progress tracking appear only after generation.

## Progress Tracking

Every generated skill budget should become trackable immediately. The user should be able to log practice hours against each skill, see progress bars, and preserve those logs locally. This is the bridge back to the original Skill Tracker idea: a possible self only becomes real through visible practice.

## Target Research Logic

The system prompt should push the model to build a target profile before prescribing practice.

- Concrete role or company: look for official job descriptions, career pages, internship requirements, public research profiles, and portfolio signals.
- Abstract famous-person aspiration: translate into capabilities, habits, constraints, and evidence, not imitation.
- Elite research goal: include publications, paper reproduction, ML systems, internships/lab experience, and research taste when relevant.
- Government/regulated goal: include eligibility gates, education requirements, official internship paths, documentation, and project evidence.

## Tone

Warm, direct, and non-corporate. The app should feel like a private studio, not a performance management tool.
