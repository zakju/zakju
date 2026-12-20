# zakju

*Using open knowledge and artificial intelligence to enhance natural intelligence.*

Cybersecurity student focused on network security and systems, working toward a master's in cybersecurity or AI. Every project here is planned, built, tested and improved, with the reasoning behind each decision written down.

## Study Courses

Self-built courses for certifications, graduate prerequisites and languages, each with a stated goal and a way to measure whether the method works. They pair concise lessons and diagrams with spaced-repetition (Anki) cards, and practice tests to find weak areas. The teaching technique is adapted to each subject.

| Course | Goal | How it's measured | Skills it shows |
|---|---|---|---|
| [FAA Part 107](https://github.com/zakju/part-107-course) | Pass the Remote Pilot knowledge test and keep the knowledge | Practice scores by test area, final score vs. national average, retest at 6 months | Aviation regulations, airspace and sectional charts, aviation weather, risk management |
| [AI Foundations](https://github.com/zakju/ai-foundations-course) | Meet the math prerequisites for a master's in AI or cybersecurity | Final exam score for each part, three from-scratch builds passing their checks, card retention at 3 and 12 months | Probability and statistics, linear algebra, gradients, Python and NumPy (linear regression, PCA, logistic regression) |
| [FCC Ham Technician](https://github.com/zakju/fcc-ham-technician-course) | Pass the Technician exam with minimal study time | Exam score, study hours, practice-score trend, card retention at 3 and 12 months | RF fundamentals, electronics, antennas, radio regulations |
| [Lernpfad (German)](https://zakju.github.io/lernpfad/) | Take a beginner from CEFR A1 to C2, each level confirmed by an official model test. A1 is in development: units 0 to 3 of 18 are online, with lessons, flashcards, guided conversations and graded readers | Model-test score per module against the 60% pass mark, study hours per level, coverage of the official word lists, retest at 6 months | Language acquisition, curriculum design from the CEFR and Goethe-Institut handbooks, spaced repetition, building a static course website |

These courses follow the same loop as the build projects: research the exam outline, build the material, test against practice exams, and improve what the results expose.

## Projects

| Project | What it is | Skills it shows |
|---|---|---|
| Homelab | A portable 10-inch rack lab: OPNsense firewall, VLAN switch and Proxmox host, designed security-first | Network segmentation, firewall rules, intrusion prevention (Suricata), VPN remote access (WireGuard), security monitoring (Security Onion, Wazuh), threat-aware documentation |
| FPV Drone Development | Custom FPV drone builds, from parts selection to flight testing and maintenance | Electronics integration, soldering, embedded firmware (Betaflight), radio systems, 3D-printed parts, troubleshooting |
| Gaggiuino Conversion | Converting an espresso machine to open-source microcontroller control with pressure and temperature sensing | Embedded hardware, mains-voltage safety, sensor integration, 3D printing |

## How the Projects Are Run

- **One method across every project:** Research → Preparation → Implementation → Validation → Improvement, as an iterative loop rather than a straight line.
- **Decisions with sources:** each choice records the options considered, the trade-offs and where the information came from.
- **Tested, not assumed:** designs are validated against defined tests, and failures are logged with their fixes.
- **Safe publishing:** the designs and the reasoning are public; identifiers, secrets and open weaknesses are not.
- **Free to learn from:** the Part 107, FCC Ham Technician and AI Foundations courses are free and open: content under CC BY-SA 4.0 and code under the MIT License, so they can be reused and adapted with credit. Lernpfad is free to use but all rights reserved.

The repositories are also a research record and an experiment in AI-assisted research: AI tools help find sources, compare options and check the records, while the decisions, builds and testing are the owner's.
