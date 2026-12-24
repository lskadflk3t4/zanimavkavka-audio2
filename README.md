# zanimavkavka-audio2

The second audio site for **Language Drills** ([lskadflk3t4/zanimavkavka](https://github.com/lskadflk3t4/zanimavkavka)).
The first one, [zanimavkavka-audio](https://github.com/lskadflk3t4/zanimavkavka-audio), is close to the 1 GB GitHub Pages
limit, so **new recordings go here**.

Served at `https://lskadflk3t4.github.io/zanimavkavka-audio2/`. That is the same web address as the program, so the program
can save these files for offline use and cut clips from them. The repo must be **public** and have **Pages turned on**
(Settings → Pages → Deploy from a branch → `main` / root), or the program can't load the files.

Folders keep the same names as in the first site (`audio-6`, `audio-de`, `audio-ru` …). Only the site differs.

| File | What |
|---|---|
| `audio-6/066.webm` … `069.webm` | 播客 — four slow scripted dialogues, HSK 1–3 (my day, survival skills, the weekend, the evening) |
| `audio-6/070.webm` | 播客 — 大年三十的晚餐 (New Year's Eve dinner) |
| `audio-6/071.webm` | 播客 — big city or quiet village? |
| `audio-6/072.webm`, `073.webm` | 播客 — 观落阴 and 冥婚 (Taiwanese storytelling) |
| `audio-6/074.webm` | 播客 — the 2022 Shanghai lockdown |
| `audio-6/075.webm` | 播客 — 为什么越睡越累 (why you are still tired after a weekend in bed) |
| `audio-6/076.webm` | 播客 — 为什么越沉默，运气越好 (why keeping plans secret brings good luck) |
| `audio-de/v19.webm` | Hören · Podcasts — bus accident on the A24 |
| `audio-de/v20.webm` | Hören · Podcasts — Grundgesetz Article 37 |
| `audio-de/v21.webm` | Hören · Podcasts — explosion at the Prva Iskra plant in Serbia (Thema des Tages) |
| `audio-de/v22.webm` | Hören · Podcasts — the secret slaughterhouse of the Serbian mafia (Simplicissimus) |
| `audio-de/v23.webm` | Hören · Podcasts — the mysterious murder in Room 1046 (Simplicissimus) |
| `audio-de/v24.webm` | Hören · Podcasts — Austrian Eurofighter pilot Patrick Wöss (Thema des Tages) |
| `audio-de/v25.webm` | Hören · Podcasts — why so many people are leaving Bulgaria (YouTube explainer) |
| `audio-ru/serbiya-37.mp3` | Аудирование, lesson 37 — explosions in Serbia |
| `audio-ru/levye-pravye-38.mp3` | Аудирование, lesson 38 — left and right (Politfak) |
| `audio-de/v26.webm` | Hören · Podcasts — a month of only good news (YouTube self-experiment) |
| `audio-ru/kommersant-40.mp3` | Аудирование, lesson 40 — how Kommersant was killed (Novaya Gazeta Europe) |
| `audio-ru/erzhenkov-bezdna-2-41.mp3` | Аудирование, lesson 41 — Sergei Erzhenkov interview in Kasimov, part 2 |
| `audio-6/078.webm` … `081.webm` | 播客 · HSK 样卷 — the listening tests of the official HSK sample papers, levels 1, 2, 3 and 4 |
| `audio-6/082.webm` … `084.webm` | 播客 · HSK 样卷 — the listening tests of the sample papers for levels 5, 6 and 7–9 |

About 185 MB so far.

## Adding a recording

1. Put the file here, in the folder the program expects, and push.
2. In the program repo, add its path to `MEDIA2_FILES` in `sw.js`, run `python3 tools/build_shell.py`, and raise `VERSION`.
   Files on that list are loaded from this site and saved for offline use. All other files still come from the first site.

`.nojekyll` is on purpose: with it, GitHub Pages publishes the files as they are, without a Jekyll build.
