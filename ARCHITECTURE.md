# Architecture

```
Citizen situation → deterministic intent + situation classifier → mocked journey/state
                                                                  ↓
                         status translator → responsibility → one next action
                                                                  ↓
                     RTO decision → evidence checklist → follow-up / escalation
```

## Components

- `index.html`: semantic application shell, navigation, and live-status region.
- `app.js`: scenario catalog, Hindi/Hinglish intent fallback, status interpretation, next-action logic, RTO decision, recovery flows, language switching, and synthetic dashboards.
- `styles.css`: responsive layout, status hierarchy, high-contrast colors, visible focus states, semantic control styling, and mobile breakpoints.

## Production evolution

Keep the separation explicit in production: an optional AI/NLU adapter returns only an intent and situation; deterministic, versioned journey rules produce the citizen-facing explanation and next action. Replace the mock records with verified official rules and live integrations only after access, privacy, and reliability controls are in place. Keep the deterministic fallback for reliability.
