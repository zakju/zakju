# zakju

Self-study, built as a system: each subject gets a clear goal (usually a recognized exam), a study tool built with AI assistance, and a written way to tell whether the tool actually works.

## Study systems

| Project | Goal | How it is measured | Status |
| --- | --- | --- | --- |
| **Part 107 Anki** | Pass the FAA Part 107 remote pilot knowledge test | Practice exams to find weak areas (not drilled), then the real test | Lessons done, cards in progress |
| **FCC Ham Technician Anki** | Pass the FCC Amateur Radio Technician exam with minimal study time, keeping the concepts that are useful in practice | Concept cards plus the official question pool, then the real exam | Deck built |
| **German Anki** | Pass the Goethe-Zertifikat matching each Rocket German level (A1: Start Deutsch 1 first) | Goethe practice test at the start, halfway and end of each level, Anki retention and study time, then the real exam | Level 1 in progress |

## How the projects are built

- **Anki decks generated from source files** (YAML or CSV) by a build script, with stable note IDs so updates keep review history.
- **Official sources first:** the FAA Airman Certification Standards, the NCVEC question pool and FCC Part 97, and the Goethe-Institut's exam specifications.
- **Pictures and memory:** vocabulary is tied to distinct drawings and hand-picked photos rather than translations.
- **AI use, stated openly:** Claude drafts cards, scripts and documentation; the owner sets goals, makes decisions and does the studying. Each repository has an "AI use" section.
- **Experiment logs** record what was decided, what changed and how the study is going.

Repositories are private while they are built. The German deck stays private because it contains paid course content; only its tools may be published.
