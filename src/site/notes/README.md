---
{"dg-publish":true,"permalink":"/readme/","noteIcon":"","dg-note-properties":{}}
---

<div align="center">

# BSc.CSIT — Study Notes Vault

**Tribhuvan University (TU), Nepal · Batch 2080**

Course notes, past exam papers, and practice code — organized in one Obsidian vault

</div>

---

## About

This repository is a personal **study vault and practice workspace** for the **BSc.CSIT** curriculum of **Tribhuvan University (TU), Nepal**, compiled by **Adarasha Gaihre (aakku106)**.

Everything is organized in **one vault** (`BSc.CSIT`) with one folder per semester:

- **📚 Course notes & syllabi** — structured Obsidian notes per subject, including the official **2079 curriculum** syllabus extracted for all 55 subjects across the 8 semesters.
- **🛠 Syllabus extraction tools** — the source PDF and the Python scripts used to regenerate the syllabus notes live in `assets/` (see `assets/README.md`).
- **🗂 Past exam papers (Old_sets)** — scanned/typed TU question papers organized by Nepali Bikram Sambat (BS) year.
- **💻 Practice code** — independent C# / .NET projects under `6th_sem/DOTNET/`.

🌐 **Published website:** <https://www.adarashagaihre.com.np/csit/> (site source: `aakku106/csit`)

> **Note.** This is a **study/learning repository**, not a shipped application. The code here is teaching snippets and scratch practice. The repo may not contain notes for _every_ topic of _every_ subject — course content and syllabi evolve, and notes are not guaranteed to be current. The owner holds **no rights** to third-party content included (past question papers, syllabus sources, reference PDFs).

---

## Semesters

| Semester | Folder | Hub Note | Status |
| -------- | ------ | -------- | ------ |
| 1st Semester | `1st_sem/` | [`1st_sem/1st_sem.md`](1st_sem/1st_sem.md) | Syllabus available |
| 2nd Semester | `2nd_sem/` | [`2nd_sem/2nd_sem.md`](2nd_sem/2nd_sem.md) | Syllabus available |
| 3rd Semester | `3rd_sem/` | [`3rd_sem/3rd_sem.md`](3rd_sem/3rd_sem.md) | Syllabus available |
| 4th Semester | `4th_sem/` | [`4th_sem/4th_sem.md`](4th_sem/4th_sem.md) | Syllabus available |
| 5th Semester | `5th_sem/` | [`5th_sem/5th_sem.md`](5th_sem/5th_sem.md) | Syllabus available |
| **6th Semester** | **`6th_sem/`** | **[`6th_sem/6th_sem.md`](6th_sem/6th_sem.md)** | **Available · Batch 2080 · 2083 BS** |
| 7th Semester | `7th_sem/` | [`7th_sem/7th_sem.md`](7th_sem/7th_sem.md) | Syllabus available |
| 8th Semester | `8th_sem/` | [`8th_sem/8th_sem.md`](8th_sem/8th_sem.md) | Syllabus available |

All semester hubs link back to the master hub [`BSc.CSIT.md`](BSc.CSIT.md) (the website home page). Every subject now has a subject hub and a `Syllabus.md` extracted from the official 2079 syllabus/grading PDF (kept in `assets/` with the extraction tools); 6th semester also has notes, past papers, exam analysis, and labs.

---

## 6th Semester Subjects

| Subject | Folder | Hub Note | Units |
| ------- | ------ | -------- | ----- |
| **Compiler Design & Construction** | `6th_sem/CDC/` | [`6th_sem/CDC.md`](6th_sem/CDC.md) | 4 |
| **.NET-Centric Computing** | `6th_sem/DOTNET/` | [`6th_sem/DotNet.md`](6th_sem/DotNet.md) | 9 |
| **E-Commerce** | `6th_sem/E-Com/` | [`6th_sem/E-commerce.md`](6th_sem/E-commerce.md) | 7 |
| **E-Government** | `6th_sem/E-Gov/` | [`6th_sem/E-government.md`](6th_sem/E-government.md) | 6 |
| **Software Engineering** | `6th_sem/SE/` | [`6th_sem/Software Engenearing.md`](6th_sem/Software%20Engenearing.md) | 10 |
| **Technical Writing** | `6th_sem/TW/` | [`6th_sem/Technical Writing.md`](6th_sem/Technical%20Writing.md) | 12 |

---

## The "What to Read" (Exam Analysis)

The highest-signal documents are the **exam-analysis notes** — topic-wise frequency analyses of every past exam set, with **priority tiers** that say _what to study first_:

- **Software Engineering** → [`6th_sem/SE/EXAM.md`](6th_sem/SE/EXAM.md)
- **Technical Writing** → [`6th_sem/TW/EXAM.md`](6th_sem/TW/EXAM.md)
- **Compiler Design & Construction** → [`6th_sem/CDC/Exam.md`](6th_sem/CDC/Exam.md)
- **.NET-Centric Computing** → [`6th_sem/DOTNET/EXAM.md`](6th_sem/DOTNET/EXAM.md)
- **E-Commerce** → [`6th_sem/E-Com/EXAM.md`](6th_sem/E-Com/EXAM.md)
- **E-Government** → [`6th_sem/E-Gov/EXAM.md`](6th_sem/E-Gov/EXAM.md)

---

## Repository Layout

```text
├── BSc.CSIT.md                 # Master hub / website home
├── README.md                   # This file
├── AGENTS.md                   # Agent & contributor guidance
│
├── assets/
│   ├── B.Sc_.-CSIT-Syllabus-Grading_2079.pdf   # Official 2079 syllabus source
│   ├── README.md               # How to regenerate the syllabus notes
│   └── tools/                  # PDF → Markdown extractor + site sync scripts
│
├── 1st_sem/                    # One folder per semester
│   ├── 1st_sem.md              # Semester hub (subjects + syllabus links)
│   ├── <Subject>.md            # Subject hub
│   └── <Subject>/Syllabus.md   # Official 2079 syllabus
├── 2nd_sem/ ... 5th_sem/ ... 7th_sem/ ... 8th_sem/   # Same pattern (syllabi extracted)
│
├── 6th_sem/                    # 6TH SEMESTER (available)
│   ├── 6th_sem.md              # Semester hub
│   ├── FrontPage.pages/.pdf    # 6th-sem lab report front page
│   ├── CDC.md                  # Compiler Design hub
│   ├── CDC/
│   │   ├── Syllabus.md
│   │   ├── Exam.md             # Exam analysis (priority tiers)
│   │   ├── Old_sets/           # 8 past papers (2075–2081 + Models)
│   │   └── LAB/
│   ├── DotNet.md               # .NET hub
│   ├── DOTNET/
│   │   ├── Syllabus.md
│   │   ├── EXAM.md
│   │   ├── Old_sets/           # 6 past papers (2076–2081 + Model)
│   │   ├── LAB/                # Lab tasks + code + PDF scans
│   │   ├── DB/ADO.NET.md
│   │   ├── Day1/  Day2/        # Console demo projects
│   │   ├── API/learnAPI/       # ASP.NET Core Web API + Swagger
│   │   ├── MVC/learnMVC/       # ASP.NET Core MVC web app
│   │   └── DB/LearnDB/         # EF Core + PostgreSQL console app
│   ├── E-commerce.md           # E-Commerce hub
│   ├── E-Com/
│   │   ├── Syllabus.md
│   │   ├── EXAM.md
│   │   ├── Answers.md
│   │   └── Old_sets/           # 5 past papers (2076–2081)
│   ├── E-government.md         # E-Government hub
│   ├── E-Gov/
│   │   ├── Syllabus.md
│   │   ├── EXAM.md
│   │   └── Old_sets/           # 7 past papers (2076–2082 + Model)
│   ├── Software Engenearing.md # Software Engineering hub (typo intentional)
│   ├── SE/
│   │   ├── Syllabus.md
│   │   ├── EXAM.md             # Exam analysis (priority tiers)
│   │   └── Old_sets/           # 7 past papers (2076–2081 + Models)
│   ├── Technical Writing.md    # Technical Writing hub
│   └── TW/
│       ├── Syllabus.md
│       ├── EXAM.md             # Exam analysis (priority tiers)
│       └── Old_sets/           # 8 past papers (2074–2081 + Model)
│
└── .obsidian/                  # Obsidian config (Digital Garden plugin, themes)
```

> Notes use Obsidian conventions (YAML frontmatter + `[[wikilinks]]`). Links use **full vault paths** like `[[6th_sem/CDC/Syllabus]]` so they resolve on both Obsidian and the published website.

---

## 💻 .NET Projects

Each project is an **independent `.csproj`** targeting `net10.0`. There is **no solution file (`.sln`)** and no shared root build.

```bash
# Build a single project (run from inside its directory)
cd 6th_sem/DOTNET/Day1 && dotnet build
```

| Project                        | Type                 | Highlights                                                                      |
| ------------------------------ | -------------------- | ------------------------------------------------------------------------------- |
| `6th_sem/DOTNET/Day1`          | Console app          | Language / OOP demos                                                            |
| `6th_sem/DOTNET/Day2`          | Console app          | Delegates, `Action`/`Func`/`Predicate` demos                                    |
| `6th_sem/DOTNET/API/learnAPI`  | ASP.NET Core Web API | Swagger, DI example (`AddScoped<INotificationService, SmsNotificationService>`) |
| `6th_sem/DOTNET/MVC/learnMVC`  | ASP.NET Core MVC     | Razor views with runtime compilation + `MapStaticAssets`                        |
| `6th_sem/DOTNET/DB/LearnDB`    | EF Core console      | **PostgreSQL** backend (requires a running Postgres)                            |

> **DB note.** `6th_sem/DOTNET/DB/LearnDB/Program.cs` reads the connection string from the `POSTGRES_CONNECTION_STRING` env var (defaulting to `Host=localhost;Port=5432;Database=postgres;Username=$USER`), uses `EnsureCreatedAsync` (no migrations), and validates via `CanConnectAsync`. A "PostgreSQL connection failed" warning is **expected** unless a local Postgres is running — the safe fallback is intentional, not a bug.

---

## 🧰 Toolchain & Requirements

- **.NET 10 SDK** (`net10.0` target). Developed on `dotnet --version` `10.0.301`.
- **Build** is the only code verification step — there is **no lint / test / CI** configuration for the .NET projects.
- **Obsidian Vault** — open the repo root in [Obsidian](https://obsidian.md/).
- **Syllabus extractor** — Python 3 + Poppler (`pdftotext`); see `assets/README.md` for regeneration commands.
- **Website** — the published Digital Garden site is generated from the `dg-publish: true` notes by the Digital Garden plugin into the `csit` repo.

---

## 🗂 Past Exam Papers (Old_sets)

- Organized in each subject's `Old_sets/` directory, **named by BS year** (e.g. `2076.md` → exam from 2076 BS).
- Some folders include **Model papers** (`Model.md`, `Model_I.md`, `Model_II.md`, `Mode_I.md`) — practice sets modeled on the real exam format.
- Papers typically follow the TU structure of **Section A / Section B** questions.

---

## 🤝 Contributing

This is a **personal study repository**. Direct pull requests are not expected — but if you spot a genuine correction or have notes for a missing topic, feel free to open an **issue**. Forking for your own studies is welcome.

---

## ⚖️ Disclaimer

- This is a **personal learning resource**, not an official TU publication.
- **Syllabi and course content may change**; the notes are not guaranteed to be up to date.
- The owner holds **no rights** to any third-party content included (past question papers, official syllabus text, or reference PDFs).

---

<div align="center">

**Made with ☕ and a lot of semester pressure**

_Adarasha Gaihre (aakku106) — Batch 2080_

</div>
