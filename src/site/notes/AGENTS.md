---
{"dg-publish":true,"permalink":"/agents/","noteIcon":"","dg-note-properties":{}}
---

# AGENTS.md

Personal **BSc.CSIT (TU Nepal, Batch 2080)** study vault by Adarasha Gaihre (aakku106). One Obsidian vault covering all 8 semesters: official 2079 curriculum syllabi are extracted for every subject, while 6th semester also has notes, past exam papers, exam analysis, and labs. It mixes course notes (syllabi + past exam papers) with practice C#/.NET code. It is a knowledge base and learning scratch space, **not a shipped application** — treat the .NET code as teaching snippets, not production.

- Vault repo: `aakku106/BSc.CSIT` (renamed from `Bec.CSit_6th_sem`)
- Website repo: `aakku106/csit` (renamed from `BSc.CSIT-6th-sem-notes`), published at `https://www.adarashagaihre.com.np/csit/`

Course content/syllabus may change over time and notes are not guaranteed up to date. The owner holds **no rights** to any third-party content included (old question papers, syllabus sources, reference PDFs).

## Repo layout

- **Root**
  - `BSc.CSIT.md` — master hub and the **single website home page** (`dg-home: true` only here).
  - `README.md`, `AGENTS.md` — repo documentation (published as `/readme/` and `/agents/`).
  - `assets/` — source material and tooling, **not copied to the published site**: `assets/B.Sc_.-CSIT-Syllabus-Grading_2079.pdf` (official 2079 syllabus/grading PDF), `assets/README.md` (workflow), and `assets/tools/` (`extract_syllabus.py`, `parse_syllabus.py`, `build_syllabi.py`, `sync_site.py`, `folder_slugs.json`). Regenerate all non-6th syllabi/hubs with `python3 assets/tools/extract_syllabus.py` (add `--check` to verify without writing); the generator is tailored to the 2079 PDF layout, so update `COURSES`/formatting helpers if the curriculum PDF changes.
  - `1st_sem/` … `8th_sem/` — one folder per semester.
- **Each semester folder** `<nth>_sem/`
  - `<nth>_sem.md` — semester hub note listing subjects, codes, type, hubs, and syllabus links (also links back to `[[BSc.CSIT]]`).
  - `<Subject>.md` — subject hub note (lives inside the semester folder, e.g. `6th_sem/CDC.md`, `1st_sem/Introduction to Information Technology.md`).
  - `<Subject>/` — subject materials (e.g. `6th_sem/CDC/`, `1st_sem/IIT/`): every subject has `Syllabus.md`; 6th semester also has `Old_sets/`, notes, `LAB/`, and code.
  - For 1st–5th, 7th, and 8th semesters, hub stems are the **full course titles** from the 2079 PDF and folder names are short subject codes (e.g. `1st_sem/Introduction to Information Technology.md` + `1st_sem/IIT/Syllabus.md`). The semester hub table is the authoritative list of all subjects and folders.
  - Extracted syllabus notes use `Topic: "Syllabus"`, `Year: "2079"`, no `Batch` field, and preserve the source unit structure (`## Unit N. Title (X Hrs.)`). Do not alter existing 6th-semester syllabus files, which are curated separately with source links.
- **6th semester subjects/paths**
  - `6th_sem/CDC/` (Compiler Design & Construction), hub `6th_sem/CDC.md`, exam analysis `6th_sem/CDC/Exam.md`
  - `6th_sem/DOTNET/`, hub `6th_sem/DotNet.md`, exam analysis `6th_sem/DOTNET/EXAM.md`
  - `6th_sem/E-Com/`, hub `6th_sem/E-commerce.md`, exam analysis `6th_sem/E-Com/EXAM.md`
  - `6th_sem/E-Gov/`, hub `6th_sem/E-government.md`, exam analysis `6th_sem/E-Gov/EXAM.md`
  - `6th_sem/SE/`, hub `6th_sem/Software Engenearing.md`, exam analysis `6th_sem/SE/EXAM.md`
  - `6th_sem/TW/`, hub `6th_sem/Technical Writing.md`, exam analysis `6th_sem/TW/EXAM.md`
- **Exam analysis** = highest-signal "what to read" notes (topic-wise frequency over old sets with priority tiers):
  - `6th_sem/SE/EXAM.md`, `6th_sem/TW/EXAM.md`, `6th_sem/CDC/Exam.md`, `6th_sem/DOTNET/EXAM.md`, `6th_sem/E-Com/EXAM.md`, `6th_sem/E-Gov/EXAM.md`
- **Notes are Obsidian**: use YAML frontmatter (`Course: "[[BSc.CSIT]]"`, `Semester: 6`, `Batch: "2080"`, `Year: "2083"`, `tags`; new 2079 syllabi use `Year: "2079"` without `Batch`) and `[[wikilink]]` cross-references (incl. anchors like `[[6th_sem/CDC/Syllabus#Unit X]]`). Match this style in new notes; do not convert links to plain markdown.
- **Always use full vault-relative paths in wikilinks** — e.g. `[[6th_sem/CDC/Syllabus]]`, not `[[Syllabus]]`. Add `Semester: <n>` to new semester/subject notes and put them in the matching `<nth>_sem/` folder. The Digital Garden site resolves links from `src/site/notes/` by exact path, so unprefixed/short links break on the website.
- **Publishing**: add `dg-publish: true` to notes that should appear on the website. Only `BSc.CSIT.md` has `dg-home: true`. The Digital Garden plugin publishes to the `csit` repo, where the Eleventy site lives under `src/site/notes/` (mirrors this vault's relative paths).

## .NET projects (6th sem)

Code lives under `6th_sem/DOTNET/` as multiple independent projects — there is **no `.sln`** and no shared root build. Run `dotnet build` **inside each project directory**; do not expect a single solution to build them all. `.claude/settings.local.json` whitelists `dotnet build`.

| Project                             | Type                 | Notes                                                                                                                               |
| ----------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `6th_sem/DOTNET/Day1`, `Day2`       | console app (`Exe`)  | simple language demos                                                                                                               |
| `6th_sem/DOTNET/API/learnAPI`       | ASP.NET Core Web API | Swagger; DI example (`AddScoped<INotificationService, SmsNotificationService>`)                                                     |
| `6th_sem/DOTNET/MVC/learnMVC`       | ASP.NET Core MVC web | Razor views; uses `Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation` + `WebApplication.MapStaticAssets`                            |
| `6th_sem/DOTNET/DB/LearnDB`         | EF Core console      | **PostgreSQL** — requires a running Postgres                                                                                        |
| `6th_sem/DOTNET/LAB/LAB*`           | ASP.NET Core MVC labs| lab projects (separate `.csproj` each)                                                                                              |

### DB project quirk

`6th_sem/DOTNET/DB/LearnDB/Program.cs` reads the connection string from the `POSTGRES_CONNECTION_STRING` env var, defaulting to `Host=localhost;Port=5432;Database=postgres;Username=$USER`. It uses `EnsureCreatedAsync` (no migrations) and calls `CanConnectAsync` to validate. Expect a "PostgreSQL connection failed" unless a local Postgres is running — falling back safely is intended, not a bug.

## Toolchain

- Requires **.NET 10 SDK** (`net10.0`); `dotnet --version` is `10.0.301` on this machine.
- Syllabus extraction requires Python 3 and Poppler's `pdftotext`; see `assets/README.md`.
- Not an app-prod repo: no lint/test/CI config exists for the vault. Build is the only verification step for code.
- Obsidian vault: `.obsidian/` holds editor settings/themes/plugins (Digital Garden token lives in gitignored `data.json`), no note content.
- Known filename typos are **intentional and self-consistent** — don't "fix" them: `Software Engenearing.md` (hub), `Mode_I.md` (SE set), `NotificationServive.cs`. Note `TW/EXAM.md` is the normal spelling.

## Git

- Single `main` branch; remote `origin` (GitHub, `aakku106/BSc.CSIT` after rename).
- `bin/`, `obj/`, `*.dll` are gitignored — never commit build artifacts.
- Large media (`.mp4`, `.m4a`, PDFs, `.pages`, `.pptx`) is intentionally kept in the vault/repo — do not delete or exclude it during restructuring.
- Commit style from history: short imperative summaries per change (e.g. "Add StudentController and Student model").
