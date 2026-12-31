# Good Friend Games

Small educational games. Each game lives in its own folder as a single HTML file: download it and open it in any web browser. No install, no server.

**Play online:** https://sashagutfraind.github.io/goodfriendgames/

## Games

### [Alphabet Maze](alphabet-maze/index.html)

A magnetic alphabet board for ages 3–7, in English, Spanish, Russian, Hebrew and Arabic.

- **Alphabet:** drag each magnet letter into its slot along a winding groove, in alphabetical order. Letter names are spoken and shown in every mode; in Hebrew spelling a tile reads its letter and vowel (e.g. תַּ: “tav, patach”). Hebrew always includes the pairs בּ/ב, כּ/כ, פּ/פ, שׁ/שׂ; final letters (ך ם ן ף ץ) join on Medium and Hard. Hebrew and Arabic run right to left.
- **Spell words:** hear a word, see its picture, and build it from letters, in order from the first letter to the last (the next slot glows; rightmost first in Hebrew and Arabic). Hebrew words carry full niqqud; Arabic words appear joined once finished.
- **Optional extras for Spell words** (grown-up settings): *Type the word* — after the magnets, the child types the word on the keyboard from memory (Hebrew without niqqud, either spelling; Spanish accents and Arabic hamza optional); *Penalty word* — any mistake on a word adds one extra word to the round.
- **Vowels · ניקוד (Hebrew):** name the picture aloud and drag in the missing vowel, using both short (ֹ ֻ ִ ֵ) and long (וֹ וּ ִי ֵי) spellings. No sound needed.
- **About 330 picture words per language** (340 English, 332 Spanish, 337 Russian, 331 Hebrew, 314 Arabic), built from one shared list of picture concepts in `alphabet-maze/words.tsv` (animals, nature, food, home, transport, body and people, places, colors, numbers). New words go from short to long, and each level starts on its own length band.
- **Spaced repetition:** each word sits in a Leitner box (0–5). A clean first try moves it up; a mistake sends it back to box 0 and the word returns later in the same game. Words come back for review after 1, 2, 4, 8 and 16 games, reviews come before new words, and a game mixes up to 5 reviews with new words. Progress is saved per language and mode in the browser; the settings show words learned and can reset them.
- **Named saves:** tap Save and type a name. Each player keeps their own settings, points and word progress, which keep saving automatically after every word. The start screen lists saved players ("Who is playing?"); grown-ups can delete players in settings. Saves stay in that browser on that device.
- Points (×1 on Easy, ×2 on Medium, ×4 on Hard), streak bonuses, sound effects and a closing tune. Grown-ups choose capital or small letters (capitals by default). Settings sit behind a grown-up gate with a grade-6 math problem.

**Play:** open `alphabet-maze/index.html` in a browser. Letter names use the device's built-in speech voices.

### [Keep the Lights On!](keep-the-lights-on/index.html)

A power grid puzzle game for grades 3–5. You are the grid operator for a cartoon town:

- Set the nuclear and gas plants (plus the uncontrollable solar farm and a grid battery) so power made matches power needed **exactly**, then press **RUN**.
- Flip switches to send power around lines knocked out by squirrels, cows, jellyfish, UFOs and solar storms, without overfilling any wire.
- Plan ahead with the hour-by-hour demand chart: the nuclear plant is slow to change.
- Seven levels, and the town is a little different every game.
- Two difficulties, set by a grown-up behind the ⚙️ button (it asks a quick math question first). **Easy** uses numbers from 1 to 9. **Medium** uses numbers from about 10 to 30, and every hour the player copies each building's demand into a calculator and adds it up correctly before the power plants unlock.
- Players save their points under their own name with 💾 **Save**. After that, their total points, stars and best scores save automatically after every hour.

Each event comes with a short real fact about how electric grids work.

**Play:** open `keep-the-lights-on/index.html` in a browser. Players, points, stars and best scores are saved in that browser.

### [Study Abroad in Time](study-abroad-in-time/index.html)

A time-travel study-abroad game for high school and up: pick a university under authoritarian rule and live through up to five academic years.

- **Atomgrad — Moscow, 1979–84**, **Liberté — Paris, 1789–94**, and **Gleichschaltung — Göttingen, 1933–38** — in English, Russian, French, German, Chinese, Spanish and Portuguese.
- Pick a background and a major; live through real historical events, side quests and moral choices.
- Pass oral exams with real questions and explanations, plus the regime's own political exam.
- Balance knowledge, standing with the authorities and connections on a tight budget, and see where you end up.

**Play:** open `study-abroad-in-time/index.html` in a browser. Progress is saved in that browser. (The old `atomgrad-student-years/` link redirects here.)

### [Atomgrad: Control Room](atomgrad-shift-one/index.html)

A satirical reactor control-room game for high school and up, in English and Russian. You play a five-shift career at a fictional Soviet nuclear plant in the 1980s, from trainee to shift supervisor.

- Move the control rods and coolant pumps to hold the multiplication factor k at 1 while following grid dispatcher orders.
- Each shift adds real reactor physics: decay heat after a shutdown, xenon poisoning after a power cut, the reactivity margin rule, and the positive void coefficient at low power.
- Event cards drawn from Soviet industrial life (shortages, blat, inspectors, a KGB visit, a socialist pledge) change your standing and the hidden risk, and some come back to haunt you in later shifts.
- After each shift, write your report. You can pad the numbers, and the Plan ratchets up from whatever you report.
- The final shift is a night-time turbine test. A factual epilogue explains how the same sequence led to the 1986 Chernobyl accident.

**Play:** open `atomgrad-shift-one/index.html` in a browser.
