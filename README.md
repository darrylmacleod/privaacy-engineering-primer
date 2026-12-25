# Privacy engineering course

An interactive course that teaches privacy engineering from first principles to advanced practice. It runs in a web browser, works offline, and has no accounts, trackers or dependencies.

- **15 modules** in three levels, about 6 to 7 hours in total
- **152 questions**, each with an explanation
- **12 hands-on labs**
- **3 decision scenarios**
- **64 glossary terms** and **64 sources**, each marked as primary or commentary

## Start

Download `privacy-engineering-course.html` and open it in a browser. Everything is in that one file, including the fonts, and it makes no network requests. Only the links to outside sources need a connection.

To run the source version instead, open `index.html`. It loads its fonts from Google Fonts when you are online and uses system fonts when you are not.

## What it covers

| Beginner | Intermediate | Advanced |
|---|---|---|
| What privacy engineering is | Data mapping and inventory | De-identification and its limits |
| Personal data and identifiability | Design strategies and patterns | Differential privacy |
| Principles and the data life cycle | Privacy threat modelling with LINDDUN | Privacy-enhancing computation |
| Privacy law for engineers | Impact assessments and privacy risk | Privacy in AI and machine learning |
| | Consent, rights requests and deletion | Running a privacy programme |
| | Encryption, hashing and tokenisation | |

### Labs

| Lab | What you do |
|---|---|
| Who stands out in the crowd? | Add attributes to a dataset and watch people become the only match |
| Shrink the sign-up form | Keep, reduce or drop each field for a real purpose |
| Breach clock | Turn the moment of awareness into deadlines |
| Beat the scanner | See what pattern matching finds in a log, and what it misses |
| Name the threat | Match seven situations to LINDDUN threat types |
| DPIA screener | Check a project against the nine EU criteria |
| Shred the key | Encrypt three copies of a record, then destroy one key |
| Reverse a hash | Recover a hashed birth date, then stop the attack |
| k-anonymity workbench | Generalise a patient table until everyone hides among five |
| Is Ana in the data? | Tune epsilon, then defeat it by asking too often |
| The two-coin survey | Learn a sensitive rate without learning anyone's answer |
| Add up secrets | Compute an average salary that no server ever sees |

### Quizzes and tests

- Each module ends with a quiz. The pass mark is 80%.
- The final assessment has 30 questions.
- Practice mode explains each answer as you go and saves the questions you miss for review.

## Your data

Progress is stored in your browser's local storage and nowhere else. **Reset progress** on the Learn page clears it. If the course is hosted as a Claude artifact, progress is also saved to your account there so that it follows you between devices.

## Change the course

There is no framework and no package to install.

| File | Contents |
|---|---|
| `index.html` | Page shell |
| `style.css` | All styles, light and dark |
| `js/content-1.js` | Beginner modules |
| `js/content-2.js` | Intermediate modules |
| `js/content-3.js` | Advanced modules |
| `js/reference.js` | Sources, glossary, scenarios and the date facts were last checked |
| `js/labs.js` | The 12 labs |
| `js/app.js` | Navigation, quizzes, tests, search and progress |
| `js/license.js` | License texts shown on the License page |
| `fonts/` | Fonts for the single-file version, with their licenses |
| `build.py` | Builds the single file |

After an edit, rebuild the single file with Python 3:

```sh
python3 build.py
```

### Question format

```js
{ q: 'Question text',
  o: ['Correct option', 'Wrong option', 'Wrong option'],
  a: 1,
  e: 'Why the answer is right.' }
```

List the correct options first. `a` is how many are correct, and the app shuffles them on display. Two other kinds exist: `k: 'order'`, with `o` already in the right order, and `k: 'num'`, with `a` as the numeric answer.

## Accuracy

Laws, standards and guidance were last checked on **25 December 2026**. They change, so confirm anything you plan to rely on at the source. The Sources page shows which references are primary and which are commentary.

This course is for education and is not legal advice. The people, companies and datasets in the labs and scenarios are invented, except where a real case is named.

## License

Copyright 2026 The Privacy Engineering Course Authors.

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attributions.

The fonts, Atkinson Hyperlegible Next and Familjen Grotesk, are under the [SIL Open Font License 1.1](fonts/). Linked laws, standards and papers belong to their publishers.
