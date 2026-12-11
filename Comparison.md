# Week 4: XML vs JSON comparison

Team members: Sai Hein Htet Aung(6715165), Hsu Yadanar(6732092)

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: Stores as attribute on the patient element such as <patient id="P-101" status="critical">
- JSON: Stores as key-value pairs inside the patient object such as "id": "P-101", "status": "critical"

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: patients.xml has no allergies element. XML has no built-in list type, so a list would be written as repeated child elements such as  <allergies>
    <allergy>penicillin</allergy>
    <allergy>latex</allergy>
</allergies>
- JSON: An array of strings: "allergies": ["penicillin", "latex"] and [] for no allergies

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 929 characters
- patients.json minified: 576 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

The indented JSON is larger because spaces, tabs and line breaks are added to make it easy for humans to read. Minified JSON removes all that whitespace but keeps the same data. A web API usually sends the minified version because it is smaller and faster to transfer.
 

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

In XML we wrote "Fever &amp; tachycardia". JSON needs nothing special for "&" – "Sepsis & dehydration" is written as it is. Inside a JSON string, only the double quote (\") and backslash (\\) must be escaped plus control characters like newline (\n) and tab (\t).
 

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| Sai Hein Htet Aung | clinic.patients[0].observations[1].value | 39.1 |
| Hsu Yadanar | clinic.patients[1].contact.preferredLanguage | English |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

We would pick JSON for websites and apps because it is shorter and easy to use with JavaScript. We would still pick XML when an older system or a rule requires it or when we need comments or attributes in the file.
  