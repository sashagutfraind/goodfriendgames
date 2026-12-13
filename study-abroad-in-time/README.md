# Study Abroad in Time

A time-travel study-abroad game: pick a university under authoritarian rule and live through up to five academic years of choices, oral exams and real historical events. Open `index.html` in any browser — no build step, no dependencies.

## Destinations

- **Atomgrad — Moscow, 1979–1984** a Soviet nuclear institute. Majors: reactor physics, computing, radiation safety, engineering economics, humanities.
- **Liberté — University of Paris, 1789–1794** the Revolution and the Terror. Majors: chemistry, mathematics & engineering, theology.
- **Gleichschaltung — University of Göttingen, 1933–1938** the Nazi takeover of a great university. Majors: physics, mathematics, law. Serious in tone.

Each destination balances three things — knowledge, how the authorities see you, and connections — plus money. Exams use real, high-school-level questions with explanations; news events are historical; classmates and choices are invented. **Escape** returns to the destinations page; progress is saved in the browser. Exam questions don’t repeat until a destination’s whole question pool has been used. Everything is available in seven languages: English, Russian, French, German, Simplified Chinese, Spanish and Portuguese (choose from the menu in the top bar).

## Adding a destination

Each destination is one self-contained era object in `index.html` (see `P_ERA` or `G_ERA`): stats labels, calendar, origins, majors, exam question banks, political-exam questions, events, endings, epilogue lines and badges. Write one, add any new scenes to `SC`, and list it in `ORDER`. The engine needs no changes.
