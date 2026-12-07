# learning-structured-outputs

parses cricket commentary into structured json using gemini and zod (`extract.js`).

practiced:
- strict json output with a zod schema, few-shot examples, and temperature 0
- reasoning field + boolean flag to catch prompt injections
- token counting, stripping noisy payload fields, and retries

```bash
npm install
cp .env.example .env # set GEMINI_API_KEY
node --env-file=.env extract.js
```
