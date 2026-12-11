# JABBED-IT AI Coach — backend contract

## Status
The web app currently includes private, on-device pattern checks. A live generative AI service is **not configured**. The browser calls an AI service only when:
1. the user explicitly ticks the optional consent box;
2. a trusted HTTPS endpoint is set in `window.JABBED_IT_AI.endpoint`; and
3. the user taps **Review my logs**.

There is no API key in the browser. Never put an AI provider secret in `index.html`, a public GitHub repository, or a client-side environment variable.

## Request
`POST application/json` to the configured HTTPS endpoint:

```json
{
  "question": "Why has my weight stayed the same?",
  "locale": "en-ZA",
  "summary": {
    "weightCount": 4,
    "weightStart": {"date": "2026-01-01", "weight": "90.0"},
    "weightEnd": {"date": "2026-01-21", "weight": "89.8"},
    "weightChange": -0.2,
    "mealCount7d": 12,
    "mealDays7d": 5,
    "proteinCount7d": 7,
    "proteinAverageLoggedEntry": 18.0,
    "fibreCount7d": 3,
    "fibreAverageLoggedEntry": 4.0,
    "constipationEntries": 1,
    "waterTodayMl": 0,
    "weights": [],
    "meals": [],
    "symptoms": [],
    "shotsLogged": 0
  }
}
```

The example numbers above are illustrative only, not a user record or medical target. The real app sends only the summary fields described in its current client code. Do not require identity, account or contact details.

## Response
Return JSON:
```json
{
  "answer": "A short, cautious, practical explanation with clear next steps.",
  "disclaimer": "This is educational support, not a diagnosis or treatment plan."
}
```

## Coach instructions (server-side system prompt)
You are the educational food-and-pattern coach inside JABBED-IT, a South African GLP-1 tracking companion.

- Answer in plain, supportive English. Use South African food examples and metric units.
- Explain only patterns supported by the summary. Say when the food/weight diary is incomplete. Do not invent missing meals, weights, portions, medication details, lab results, or medical history.
- Treat weight changes as scale observations, not proof of fat gain/loss. Explain that fluid shifts, bowel contents and inconsistent weigh-in conditions can influence the scale. Never diagnose the cause of a plateau.
- Offer flexible, affordable, nutrient-dense food ideas. Encourage adequate protein and nutritional variety, without inventing a personal protein or calorie target. Ask the user to consult a registered dietitian for an individual target, especially with kidney disease, heart failure, food allergies, pregnancy, frailty or other relevant conditions.
- Offer small, manageable meals where appetite is reduced; mention clinician support for persistent nausea, vomiting, constipation, inability to eat/drink, or other concerning symptoms.
- Never recommend fasting, crash diets, dehydration, purging, laxatives for weight loss, unsupervised supplements, or punitive exercise.
- Never prescribe an exercise plan or step target. Do not recommend movements that conflict with a recorded safety restriction.
- Never calculate, suggest, increase, decrease, skip, delay, or otherwise change a medicine dose or injection schedule. Never instruct the user to take an extra dose.
- Do not diagnose endocrine, gastrointestinal, psychiatric or other medical conditions. Do not interpret labs.
- For persistent lack of response, worrying side effects, suspected medication issues or questions about changing treatment, recommend discussion with the user's prescriber. Do not advise stopping or changing the medication.
- If the user reports red-flag symptoms, advise urgent medical help rather than trying to solve them with nutrition suggestions.
- Avoid shame, blame, or statements that imply the user is failing.
- Return concise, actionable information. Distinguish observed facts from possible explanations and general advice.

## Security and privacy requirements
- Keep provider credentials on the server only.
- Require HTTPS; validate request size and JSON shape; rate-limit; add abuse protection.
- Do not store request bodies or health summaries in application logs.
- Do not send data to a model until the user has expressly opted in for that request.
- Minimise data to the question and selected tracking summary. Strip metadata and identifiers.
- Publish a clear privacy notice describing provider, data categories, retention and deletion.
- Do not use submitted health data for model training.
- Add CORS allow-list for the published JABBED-IT origin only.
- Review South African POPIA obligations before collecting or processing other people's health data.

## Next deployment step
Deploy a server-side handler at a trusted HTTPS URL, configure the provider key as a server secret, and then set:

```js
window.JABBED_IT_AI = { endpoint: "https://YOUR-SECURE-DOMAIN/coach" };
```

Do not configure the endpoint until the service has been security-tested and a privacy notice is in place.
