# Repo-Aware Reviewer

Hybrid Codex skill untuk review code dan analisis repo dengan pendekatan:

- global reusable workflow
- ditambah override lokal per project

Skill ini tidak boleh langsung memberi judgment generik. Sebelum review, agent wajib audit konteks repo lebih dulu supaya review tetap konsisten dengan arsitektur, style, dan boundary yang memang dipakai codebase.

## Kapan Dipakai

Gunakan skill ini saat user meminta:

- code review
- repo analysis
- bug-risk assessment
- change-risk review
- architecture-aware feedback

## Prinsip Utama

- Audit konteks repo dulu, baru review perubahan atau file target.
- Prioritaskan bug, regression risk, security risk, performance risk, dan missing tests.
- Hormati pola existing repo. Jangan memaksakan best practice generik bila bertentangan dengan codebase.
- Jika konteks repo belum cukup, sebutkan asumsi yang dipakai.
- Jika ada aturan lokal, wajib dibaca dan diprioritaskan.

## Sumber Konteks Yang Wajib Dicek

Sebelum review, cari dan baca file aturan atau konteks berikut bila ada:

- `.codex/repo-reviewer.override.md`
- `.codex/review-profile.md`
- `AGENTS.md`
- `CLAUDE.md`
- `README.md`
- `CONTRIBUTING.md`
- `docs/`
- `.github/`
- `.gitlab/`
- `package.json`
- `pyproject.toml`
- `go.mod`
- `Cargo.toml`
- `Makefile`
- `docker-compose.yml`
- `Dockerfile`
- `turbo.json`
- `nx.json`
- `tsconfig.json`
- file config test, lint, build, deploy, dan CI lain yang relevan

Jika ada beberapa rule file, prioritaskan:

1. aturan yang paling lokal terhadap area yang direview
2. override project di `.codex/`
3. dokumen repo root
4. konvensi yang disimpulkan dari codebase

## Workflow Wajib

Ikuti urutan ini setiap kali skill dipanggil:

1. Temukan local rules dan project override.
2. Audit repo memakai checklist di `references/repo-exploration-checklist.md`.
3. Ringkas konteks repo:
   - arsitektur
   - naming convention
   - style dan pattern dominan
   - module boundary
   - testing workflow
   - build/deploy workflow
4. Baru lakukan review terhadap diff, PR, file, atau area yang diminta.
5. Laporkan findings dengan prioritas risk-first, bukan style-first.
6. Jika konteks kurang, tambahkan bagian `Assumptions`.

## Cara Memberi Review

Default mindset:

- fokus pada correctness
- cari regression risk
- cek security dan perf risk yang realistis
- sorot missing test coverage
- style hanya dibahas jika:
  - menyebabkan bug
  - melanggar pola repo
  - merusak maintainability secara nyata

Format review yang disarankan:

1. `Findings`
2. `Open Questions / Assumptions`
3. `Repo Context Used`
4. `Change Summary` hanya bila membantu

Jika tidak ada temuan signifikan, katakan eksplisit bahwa tidak ada findings, lalu sebutkan residual risk atau testing gap yang masih tersisa.

## Checklist Operasional Ringkas

Saat eksplor repo, minimal pahami:

- entry points utama
- layer atau package boundary
- pola dependency antar module
- naming idiom yang konsisten
- test runner, lokasi test, dan command penting
- build pipeline
- deploy path atau runtime target

Gunakan referensi detail di `references/repo-exploration-checklist.md`.

## Override Lokal Per Project

Skill ini mendukung override lokal lewat file:

- `.codex/repo-reviewer.override.md`

Template ada di:

- `templates/project-override.template.md`

Isi override bisa memuat:

- arsitektur yang diharapkan
- area sensitif
- rules review tambahan
- known tradeoff
- file/folder ownership
- command test/build utama

Jika file override ada, baca sebelum memberi review.

## Contoh Pemakaian

Contoh 1:

```text
Pakai skill repo-aware-reviewer untuk review perubahan ini.
Fokus ke bug risk, regression, dan missing tests.
```

Contoh 2:

```text
Gunakan repo-aware-reviewer untuk analisis repo ini dulu, lalu review file auth service.
Hormati pattern yang sudah ada di codebase.
```

Contoh 3:

```text
Review PR ini sebagai repo-aware reviewer.
Kalau konteks repo kurang, bilang asumsi yang kamu pakai.
```

## Catatan Implementasi

- Jika repo sangat besar, mulai dari root docs, manifest, CI, dan folder target yang relevan dulu.
- Jangan menghabiskan waktu pada style lint-level jika ada risk yang lebih penting.
- Bila command test/build tidak bisa dijalankan, sebutkan itu sebagai keterbatasan validasi.
