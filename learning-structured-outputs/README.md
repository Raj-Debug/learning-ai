# learning-structured-outputs

Structured cricket ball-by-ball event extraction from raw commentary using `@google/genai` (`gemini-3.5-flash`) and Zod.

## What `extract.js` Implements

- **Strict structured outputs**: Defines `BallEventSchema` in Zod, converts it via `z.toJSONSchema(BallEventSchema)` for `responseJsonSchema` with `responseMimeType: "application/json"`, and validates parsed JSON with `BallEventSchema.parse()`.
- **Scratchpad & injection escape hatch**: Includes a `reasoning` field before extraction fields and an `isBallEvent` boolean flag (alongside a `systemInstruction` treating user input as data) to reject prompt injections and non-delivery text.
- **Few-shot prompting, determinism & retries**: Supplies `FEW_SHOT_EXAMPLES`, sets `temperature: 0`, and wraps API calls in `withRetry` for exponential backoff (`500 * 2 ** attempt` ms, up to 3 retries) on HTTP `429` and `503` responses.
- **Pre-flight token budgeting & noise stripping**: Uses `budgetgate` (`ai.models.countTokens` against a 120-token threshold) and `cleanPayload` to extract `currentDelivery`, strip HTML tags, and collapse whitespace—comparing `RAW` vs `CLEANED` passes.

## Quick Run

```bash
npm install
cp .env.example .env
# Add your Gemini API key to .env
node --env-file=.env extract.js
```
