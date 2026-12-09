# ITX 4112 Week 4 Lab: Collaborative JSON Clinic Board

Teams of 2 or 3 share **one** repository. You will rebuild last week's XML patient registry with JSON: Partner A writes the data, Partner B loads it in the browser, and everyone compares JSON with XML. Use fictional records only.

Time: about 35 minutes. Follow the full instruction sheet from class; this page is the quick reference.

## Roles and files

| Role | File | TODOs | Commit message |
| --- | --- | --- | --- |
| Partner A: Data author | `patients.json` | 1–2 | `Add JSON patient records` |
| Partner B: Browser developer | `app.js` | 3–8 | `Fetch and render JSON` |
| Partner C: Message tester (teams of 3; pairs do this as an extension) | `message.js` | 9–10 | `Serialize patient message` |
| Everyone | `COMPARISON.md` | questions 1–6 | `Complete XML vs JSON comparison` |

Do not edit someone else's file. Different files means no merge conflicts.

## Partner A: patients.json

JSON does not allow comments, so the TODOs are listed here.

- **TODO 1: Add a second patient.** After the P-101 object, add a comma and a new object with `"id": "P-102"`, `"status": "stable"`, a fictional `"name"`, a `"ward"`, a `"condition"`, a nested `"contact"` object (`"phone"`, `"preferredLanguage"`), and an `"observations"` array with one object, for example `{ "code": "BP", "value": 118, "unit": "mmHg" }`.
- **TODO 2: Add an array of strings.** Give P-101 `"allergies": ["penicillin", "latex"]` and give P-102 `"allergies": []`.

Pre-commit JSON checklist:

- Every key and every string uses "double quotes".
- Numbers (`118`, `39.1`) and `true`/`false`/`null` have no quotes.
- Commas go **between** items. No comma after the last item in an object or array.
- Every `{` has a `}` and every `[` has a `]`.

## Partner B: app.js

TODO 3 fetch and check `response.ok`, TODO 4 `JSON.parse`, TODO 5 filter by status, TODO 6 name with `textContent`, TODO 7 nested value with `?.` and `??`, TODO 8 loop the observations array. Hints are in the comments.

## Partner C: message.js

TODO 9 `JSON.stringify(patient, null, 2)`, TODO 10 `JSON.parse` round trip.

## Publish

Settings → Pages → Deploy from a branch → `main` / `(root)` → Save. Test on the live URL, not by opening `index.html` from your computer (the browser blocks `fetch()` for local files).

## Submit (one per team)

1. All team member names
2. Shared repository URL
3. Live GitHub Pages URL
4. Screenshot: All patients
5. Screenshot: Critical filter
6. Screenshot: commit history showing a commit from every team member
7. `COMPARISON.md` completed and committed
