# NāmaHora

**A free, single-file Jyotisha tool that connects a name to a birth chart.**
It works two ways: it checks a birth time against the sign of the name, and it ranks the twelve signs to show which name sign suits a baby best.

By Astrogaami · www.astrogaami.com · astrogaami@gmail.com

---

## What it is

NāmaHora is one HTML file. Open it in any browser. There is nothing to install, no account and no server.

It turns a name into a rāśi by the Kaṭapayādi method. The consonants of a Devanāgarī name give digits, the digits are added, and the sum ÷ 12 gives the sign. A plain phone number works the same way. Then it uses that sign in two ways.

**1. Birth-time rectification (BTR).** If a person's name is known, the tool shows how well each birth time agrees with the name's sign. It looks at the Lagna and the divisional Lagnas (D9, D27, D60 and others) and marks the windows where they line up. This helps when a recorded birth time is uncertain.

**2. Best nāma.** For a baby, the tool tries each of the twelve signs as a temporary Lagna and scores it. It reads the lords, their placements and how they co-operate, in plain functional astrology. The result is a ranked list: which sign is strong, which is weak, and why. A name you are considering can be checked against that list at once.

## Who it helps

- **Parents** choosing a name: you see which sign supports health, learning, career, money and partnership, and which one works against them.
- **Astrologers** doing naming consultations: every score opens into its working, so you can explain it to a client.
- **Researchers** testing whether names and charts line up: every rule is a setting, so you can change one and see the effect.
- **Students**: the Help page explains each step in plain words and marks what is classical and what is a research rule.

## What you can do with it

- **Enter a chart two ways.** Paste a JHora chart, or type the birth date, time and place and let the tool calculate it. Place search finds the city and the time zone for that date, including old summer-time rules.
- **Check several names at once.** Type names separated by commas. Each is read separately and marked on the list.
- **Read any sign as a temporary Lagna.** Click a sign in the list or on the chart. The houses renumber and the chart shows it.
- **Add the family.** Add the mother, father and others. Every sign is tested against each person, so the name sits well with the family. Mark a person "must pass" if their match matters most.
- **Choose how strict to be.** Ideal, Moderate and Relaxed modes show how much risk you accept. The rule table shows exactly what each mode allows.
- **Pick the bhavas that matter.** Mark must-have areas for a client, such as health or career.
- **See the working.** Hover any mark for the reason. The Help page has a section on how the math works.

## How it works, in short

| Step | What happens |
|---|---|
| Name to sign | Kaṭapayādi digits are summed and the sum ÷ 12 gives the rāśi. |
| Step 1: body and mind | Planets pressing on the Lagna and its lord are counted by their functional nature. Too many and the sign exits. |
| Strongest-lagna checks | The 1st and 4th lords must co-operate with each bhava lord. Two or more lords of 6/8/12 on a bhava fail it. |
| Step 2: co-operation | Lord pairs (such as 1 and 10, 1 and 5) are valued by their distance. |
| Step 3: each bhava | The lord is read first, then the house, and the two are blended into a strength. |
| Family match | Each sign is tested against each person's chart. |
| Ranking | Passing signs first, then score, then tie-breakers. |

Functional astrology comes first throughout: a planet is judged by the houses it rules from the Lagna being tested.

## What it imports and what it computes

- **Imports:** a pasted JHora chart (Lagna, nine grahas, date, time, place, ayanamsa).
- **Computes:** divisional charts, house cusps, the BTR windows and all scores. With "Birth details" it also calculates the grahas and the Lagna itself (Lahiri ayanamsa, true Rahu, Moon seen from the birth place; mean Rahu and geocentric Moon are options). Checked against JHora, the planets agree to about 0.01°.
- **Online:** only the city search. Without a connection, a built-in list of cities is used and you can type coordinates yourself.

## Everything is a setting

Rules are not hidden in the code. Which houses count as helpful or hard, the weight of each bhava, how strict each mode is, which planets count as pressing, how the pillar lords are chosen: all of these sit in one configuration block and in the Settings page. Change a number and the ranking changes. This makes the tool a workbench for testing your own ideas, not only a fixed answer.

## Please read this

NāmaHora is a **research tool**. The Kaṭapayādi reading of a name is a classical device. Using it for rectification, and scoring twelve signs as a temporary Lagna, are Astrogaami research rules. They are not a classical guarantee. The tool shows its working so that you can judge it, and it should support a decision, not replace the judgement of a trained astrologer. Please test it on charts where the outcome is known before relying on it, and share what you find.

## How to use it

1. Download `NamaHora.html` and open it in a browser.
2. Press **New chart**. Paste a JHora chart, or choose **Birth details**.
3. Open **Best nāma** to see the twelve signs ranked. Open **BTR** to test a birth time against a name.
4. Type a name (or several, separated by commas) in the top box to see where it falls.
5. Open **Family** to add the parents. Open **?** for the full guide.

## Contributing

Contributions are welcome, especially:

- test charts with known results, and reports of where the rules agree or fail
- corrections to the astrology or the maths
- other languages and scripts for the name-to-sign step
- translations of the Help page

Please open an issue with the chart (birth data you are free to share), what you expected and what the tool showed. For code changes, keep them small and say which rule or setting they touch.

## Licence

Choose a licence before publishing (for example MIT for free reuse, or CC BY-SA if you want credit and share-alike) and add it here and as a `LICENSE` file.

## Credit

Built and maintained by Astrogaami. Ephemeris routines are ported from the Astrogaami tools Abhaya Hora and SantanaHora. If you use NāmaHora in your work or writing, please credit Astrogaami and link to www.astrogaami.com.
