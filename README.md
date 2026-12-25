# zakju

*Using open knowledge and artificial intelligence to enhance natural intelligence.*

Cybersecurity student focused on network security and systems, working toward a master's in cybersecurity or AI. Every project here is planned, built, tested and improved, with the reasoning behind each decision written down.

## Meletria

**[Meletria](https://www.meletria.com)** is a learning platform with a new, streamlined way to study. It combines adaptive review engines, spaced repetition and targeted lessons: the engines track what each learner knows and bring back what needs practice, while the lessons cut the noise and keep to what the goal needs. A later test with new problems shows what really stayed.

> **Status: invite-only beta, looking for new testers.** Lessons are free during the beta and open with an invitation. Testers are 18 or older and work through German from zero or math from fractions, at their own pace. To ask for an invitation, write to [meletria@sh1.mozmail.com](mailto:meletria@sh1.mozmail.com) and name the course.

| German: *Sounds of German* | Math: *Fractions* |
|---|---|
| ![First step of a German lesson in Meletria, with goals and a table of long and short vowels](images/meletria-german.png) | ![First step of a math lesson in Meletria, a problem about loading episodes before a flight](images/meletria-math.png) |

- **Prosodia · Language:** German, planned from CEFR A1 to C2. The first A1 lessons are online, with recorded dialogues in computer-made voices and a practice exam at the first checkpoint.
- **Porisma · Math:** the math behind computing and AI. Math I, from fractions to logarithms, is online; Math II has begun. An optional part, Graduate Test Math, prepares for the math of graduate admission tests.
- **Built to grow:** lessons, tests, flashcards and review run on one shared framework, kept apart from the course content. It already carries language and math, new subjects such as flight and radio are being added on the same base, and further languages can follow. German is the only language so far.
- **Security:** answer keys stay on the server, two-step sign-in is available, access is closed by default, and a written threat model links threats to controls and tests.
- **Quality:** course texts, code and the built website are checked automatically before every release. AI-simulated learners try new lessons, and AI audits look for security, speed and other faults; neither replaces human testers.
- **Built with:** TypeScript, Next.js, React, PostgreSQL (Supabase), Playwright, Vercel.

The home page is open to everyone; the code is private.

## Two-Speed Trader

A trading dashboard that extends what a person can do instead of trading for them. It starts with the whole market and narrows it, step by step, to one planned trade. The program suggests; the operator decides.

| Recon: *the whole market* | Execution: *one planned trade* |
|---|---|
| ![Sector map in Two-Speed Trader, with made-up companies as green and red boxes](images/two-speed-trader-recon.png) | ![Execution page in Two-Speed Trader, a chart of a made-up stock with stop, infil and exfil lines beside the risk and reward](images/two-speed-trader-execution.png) |

- **Process:** Sitrep → Recon → Targeting → Infil (getting in) → Exfil (getting out) → Debrief.
- **Risk first:** it works out the most to pay for a trade to be worth its risk, checks every order against fixed limits, and has a kill switch for new trades.
- **Honest testing:** ideas are judged after trading costs, next to simply holding an S&P 500 fund. More than 500 tests so far and no winner yet, failures logged too.
- **Private by design:** the dashboard opens only on the machine it runs on.
- **Two purposes:** market analysis for everyday use, and a planned security lab for practicing attack and defense. Break-in attempts from Kali Linux will target a throwaway copy with made-up data, on an isolated network. Every way in that is found becomes a fix and a permanent test.
- **Built with:** Python, local files, SQLite and 600+ automated tests.

**Planned home, on the homelab:** it is designed to run on its own virtual machine on the Proxmox host of the [homelab](#hardware-and-lab-projects) below. The way in is an encrypted SSH tunnel, and nothing is open to the internet. The setup guide is written; the server comes next.

```mermaid
flowchart LR
    PC["Operator's computer"]
    DATA["Market data"]
    subgraph LAB["Homelab"]
        NET["Firewall and<br>network"]
        subgraph PVE["Proxmox host"]
            subgraph VM["Linux virtual machine"]
                DASH["Dashboard"]
                SVC["Background<br>services"]
                STORE[("Storage")]
            end
        end
    end
    PC ==>|"SSH tunnel"| NET
    NET ==> DASH
    DATA -->|"comes in"| NET
    NET --> SVC
    SVC --> STORE
    STORE --> DASH
```

Status: in development, paper trading with a simulated broker only. The pictures use made-up stocks and prices, and the code is private. Not investment advice.

## Earlier Study Courses (Ended)

> **Status: ended, no longer in production.** These three courses are not developed or updated any more, so rules, exam questions and links in them can be out of date. The repositories stay free for anyone to view and inspect. [Meletria](#meletria) supersedes them: the first lesson of a new flight course is online there and the rest is being written, a radio course is planned, and its math course is planned to reach the AI Foundations topics, most of which are not online yet.

Free, open courses for certifications and graduate prerequisites, each planned with a stated goal and a way to measure whether the method works. They paired concise lessons and diagrams with spaced-repetition (Anki) cards, and practice tests to find weak areas. The teaching technique was adapted to each subject.

| Course | Goal | Planned measure | Skills it shows |
|---|---|---|---|
| [FAA Part 107](https://github.com/zakju/part-107-course) | Pass the Remote Pilot knowledge test and keep the knowledge | Practice scores by test area, final score vs. national average, retest at 6 months | Aviation regulations, airspace and sectional charts, aviation weather, risk management |
| [AI Foundations](https://github.com/zakju/ai-foundations-course) | Meet the math prerequisites for a master's in AI or cybersecurity | Final exam score for each part, three from-scratch builds passing their checks, card retention at 3 and 12 months | Probability and statistics, linear algebra, gradients, Python and NumPy (linear regression, PCA, logistic regression) |
| [FCC Ham Technician](https://github.com/zakju/fcc-ham-technician-course) | Pass the Technician exam with minimal study time | Exam score, study hours, practice-score trend, card retention at 3 and 12 months | RF fundamentals, electronics, antennas, radio regulations |

These courses followed the same loop as the build projects: research the exam outline, build the material, test against practice exams, and improve what the results expose.

## Hardware and Lab Projects

The repositories of these projects are private for now.

| Project | What it is | Skills it shows |
|---|---|---|
| Homelab | A portable 10-inch rack lab: OPNsense firewall, VLAN switch and Proxmox host, designed security-first | Network segmentation, firewall rules, intrusion prevention (Suricata), VPN remote access (WireGuard), security monitoring (Security Onion, Wazuh), threat-aware documentation |
| FPV Drone Development | Custom FPV drone builds, from parts selection to flight testing and maintenance | Electronics integration, soldering, embedded firmware (Betaflight), radio systems, 3D-printed parts, troubleshooting |
| Gaggiuino Conversion | Converting an espresso machine to open-source microcontroller control with pressure and temperature sensing | Embedded hardware, mains-voltage safety, sensor integration, 3D printing |

## How the Projects Are Run

- **One method across every project:** Research → Preparation → Implementation → Validation → Improvement, as an iterative loop rather than a straight line.
- **Decisions with sources:** each choice records the options considered, the trade-offs and where the information came from.
- **Tested, not assumed:** designs are validated against defined tests, and failures are logged with their fixes.
- **Safe publishing:** public repositories show the design and the reasoning; identifiers, secrets and open weaknesses stay out.
- **Free to learn from:** the Part 107, FCC Ham Technician and AI Foundations courses have ended but stay free and open: content under CC BY-SA 4.0 and code under the MIT License, so they can be reused and adapted with credit. Meletria is all rights reserved.

The repositories are also a research record and an experiment in AI-assisted research: AI tools help find sources, compare options, write code and course material, and run checks, while the goals, the decisions and the final approval are the owner's.
