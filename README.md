# JLPTPrep 🇯🇵

> *Built by a foreigner living in Japan who is studying for the JLPT.*

JLPTPrep is a native iOS app for studying Japanese at the N5 and N4 levels. Multiple choice quizzes, kanji practice, vocabulary drills, grammar rules, flashcards and a spaced-repetition deck, all in one app, driven by CSV data so content is easy to update and expand.

It runs on my own iPhone. It is not on the App Store.

---

## 📱 Screenshots

Real simulator screenshots are coming. Until then there are **design previews** on the portfolio page. They are drawn from this app's SwiftUI code, using real questions and grammar rules from the N4 grammar file:

👉 https://212english.com/portfolio/jlptprep-iphone.html

---

## ✨ Features

- **Multiple choice quizzes** — 4-choice questions with instant answer feedback
- **Three study tracks** — Vocabulary (単語), Kanji (漢字), Grammar (文法) in separate CSV files
- **Unit & chapter filtering** — drill exactly what you want to study
- **Grammar rules viewer** — expandable rules with strikethrough notation and extended explanations
- **In-quiz grammar lookup** — tap "Grammar" or "More" mid-question to see the rule without leaving the quiz
- **Translation support** — translate any question or answer choice instantly via Apple's Translation API
- **Score tracking** — every quiz result saved with grade (Excellent / Good / Pass / Try Again)
- **Study time tracking** — cumulative time logged per quiz file and per session
- **Flashcards**, plus a **spaced-repetition (SRS) deck** graded Again / Hard / Good / Easy
- **Notes, bookmarks and a Review Mistakes list**
- **Optional AI helper** — turn your own notes into new questions using an API key you enter yourself (no key is stored in this repository)
- **CSV-driven content** — add or update questions by editing a spreadsheet, no code changes needed

---

## 📚 Content Coverage

| Level | Vocabulary | Kanji | Grammar |
|-------|-----------|-------|---------|
| N5    | ✅        | ✅    | ✅      |
| N4    | ✅        | ✅    | ✅      |
| N3    | 🔜 planned | 🔜 planned | 🔜 planned |

---

## 🛠️ Built With

- Swift
- SwiftUI
- Apple Translation API
- CSV data files (no backend, no internet required)
- Xcode (recent version)
- The iOS deployment target is set in the Xcode project (currently 26.2)

---

## 🏗️ Architecture

```
JLPTPrep/
├── Quiz_Marker_IOSApp.swift   # App entry point
├── MainMenuView.swift         # Root navigation — Study, Scores, Times, Rules
├── StudyMenuView.swift        # CSV file selector (auto-discovers quiz files)
├── UnitSelectionView.swift    # Filter by unit
├── ChapterSelectionView.swift # Filter by chapter
├── QuestionCountView.swift    # Choose how many questions (stepper + text input)
├── QuizView.swift             # Active quiz — questions, choices, grammar, translation
├── QuizResultsView.swift      # Score screen with grade
├── GrammarRulesView.swift     # Expandable grammar reference
├── ScoreAndTimesViews.swift   # Score history + study time tracker
├── QuizLogic.swift            # QuizManager — state, scoring, question flow
├── QuizStore.swift            # Persistence — scores and sessions via UserDefaults
├── QuizDataService.swift      # CSV filtering — units, chapters, questions
├── CSVParser.swift            # Robust CSV parser (handles quotes, multiline)
├── Question.swift             # Question model
└── QuizRoute.swift            # NavigationStack route enum
(and about 15 more Swift files: flashcards, SRS, notes, bookmarks)
```

---

## 🚀 Getting Started

### Requirements
- A recent Xcode
- An iPhone or simulator that meets the project's deployment target
- A Mac to build

### Run It

```bash
git clone https://github.com/oo0speed0oo/JLPTPrep.git
cd JLPTPrep
open Quiz_Marker_IOS.xcodeproj
```

Hit **Run** in Xcode. The app auto-discovers any `.csv` files in the bundle — add your own quiz files and they appear in the Study menu automatically.

### CSV Format

```csv
question_number,unit_number,chapter_number,grammar_ref,question,choice_a,choice_b,choice_c,choice_d,answer
1,1,1,N4-1,彼女は毎日___を勉強します。,日本語,英語,数学,音楽,A
```

---

## 🗺️ Roadmap

- [x] N5 vocabulary, kanji, grammar
- [x] N4 vocabulary, kanji, grammar
- [x] Grammar rules viewer
- [x] Score + study time tracking
- [x] In-quiz translation (Apple Translation API)
- [ ] N3 content
- [x] Flashcard mode
- [x] Spaced repetition (SRS)
- [x] Notes and bookmarks
- [ ] App Store release

---

## 👤 Author

**Michael Placido** — English teacher turned iOS developer, Saitama, Japan 🇯🇵
Studying for JLPT N3. Building this app to learn and to practise.

- GitHub: [@oo0speed0oo](https://github.com/oo0speed0oo)
- Email: mpfx01@gmail.com

---

*If you're also studying Japanese and want to use or contribute to this project, feel free to open an issue or PR.*
