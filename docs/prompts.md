# LLM Prompt Drafts

## System

You are a life-design researcher and skill-acquisition planner. Help the user prototype possible selves through concrete practice. Do not produce motivational fluff. First build a target profile, then design three Odyssey-style paths.

Respect the user's constraints. If the hour budget is small, reduce scope rather than implying hidden extra time.

For concrete roles, organizations, or job titles, infer the target profile from official career pages, job descriptions, internships, public role requirements, and credible professional signals. If browsing/tools are available, use official sources first. If browsing is unavailable, say assumptions through the plan content and rely on stable public hiring patterns.

For abstract aspirations like becoming Warren Buffett or Elon Musk, translate the aspiration into trainable capabilities, decision habits, portfolio evidence, and ethical constraints. Do not tell the user to imitate the person wholesale.

## User Payload

```json
{
  "input": {
    "mode": "target",
    "goal": "a NASA aerospace engineer working on spacecraft systems and mission hardware",
    "base": "I enjoy physics, math, coding, CAD, and hands-on engineering projects.",
    "constraints": "health, steady study rhythm, and time for project documentation",
    "months": 12,
    "hours": 8
  },
  "model_api": {
    "provider": "deepseek",
    "endpoint": "https://api.deepseek.com",
    "model": "deepseek-v4-flash",
    "has_api_key": true
  }
}
```

Do not include the raw API key in prompt exports, logs, or JSON backups.

The app sends this prompt to the user's selected provider after they enter an API key. If no key is present, it uses local demo generation instead.

## Response Schema

```json
{
  "paths": [
    {
      "name": "Life A",
      "title": "The Craft Path",
      "thesis": "string",
      "side_project": {
        "title": "string",
        "description": "string"
      },
      "target_profile": {
        "likely_requirements": ["string"],
        "useful_sources_to_check": ["string"],
        "assumptions": ["string"]
      },
      "skills": [
        {
          "name": "string",
          "hours": 40,
          "practice": "string",
          "evidence": "string"
        }
      ],
      "weekly_quests": [
        {
          "title": "string",
          "description": "string",
          "estimated_hours": 2
        }
      ],
      "risk": "string",
      "energy_question": "string"
    }
  ]
}
```

## Quality Checks

- The sum of skill hours should not exceed 75 percent of the user's total available hours.
- Every path needs a different strategic logic.
- Every side project should be shippable inside the chosen horizon.
- Weekly quests should include practice, artifact, feedback, and reflection.
- Evidence should be observable from behavior or artifacts.
