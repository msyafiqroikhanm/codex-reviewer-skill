# Repo-Aware Reviewer Skill

Skill Codex hybrid untuk review code secara repo-aware:

- reusable secara global
- tetap adaptif per project lewat override lokal

Skill ini dirancang supaya reviewer tidak langsung memberi komentar generik. Sebelum review, agent harus eksplor repo dulu untuk memahami arsitektur, konvensi, boundary module, workflow testing, dan build/deploy yang dipakai project tersebut.

## Isi Folder Ini

Struktur yang tersedia:

```text
repo-aware-reviewer/
  SKILL.md
  agents/openai.yaml
  references/repo-exploration-checklist.md
  templates/project-override.template.md
  examples/usage.md

.codex/
  repo-reviewer.override.md
```

Keterangan:

- `repo-aware-reviewer/` adalah skill global reusable
- `.codex/repo-reviewer.override.md` adalah contoh file override lokal untuk tiap repo

## Cara Kerja Hybrid

Pendekatannya dibagi dua:

1. Skill global

Dipakai lintas repo dan berisi workflow utama:

- audit konteks repo dulu
- baca local rules
- review dengan prioritas risk-first

2. Override lokal per project

Disimpan di dalam repo target untuk menjelaskan hal-hal spesifik, misalnya:

- arsitektur
- module boundary
- area sensitif
- command test/build
- tradeoff yang memang disengaja tim

## Yang Perlu Ditaruh Di Tiap Repo

Yang perlu ada di setiap repo hanya file ini:

- `.codex/repo-reviewer.override.md`

Lokasi:

```text
<repo>/.codex/repo-reviewer.override.md
```

Kalau belum tahu semua detail project, file ini tetap boleh diisi sebagian. Skill tetap akan eksplor repo sendiri dan menyebut asumsi yang dipakai kalau konteks belum lengkap.

## Install Skill Global

### Windows

Copy folder `repo-aware-reviewer` ke:

```text
C:\Users\<username>\.codex\skills\repo-aware-reviewer
```

Contoh PowerShell:

```powershell
New-Item -ItemType Directory -Force C:\Users\<username>\.codex\skills\repo-aware-reviewer
Copy-Item -Recurse -Force .\repo-aware-reviewer\* C:\Users\<username>\.codex\skills\repo-aware-reviewer\
```

### Mac

Copy folder `repo-aware-reviewer` ke:

```text
~/.codex/skills/repo-aware-reviewer
```

Contoh terminal:

```bash
mkdir -p ~/.codex/skills/repo-aware-reviewer
cp -R ./repo-aware-reviewer/* ~/.codex/skills/repo-aware-reviewer/
```

## Setup Override Lokal Di Repo

Untuk tiap repo yang ingin direview secara repo-aware:

1. Buat folder `.codex/` di root repo bila belum ada.
2. Copy template override.
3. Isi bagian yang memang relevan.

Contoh:

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force <repo>\.codex
Copy-Item -Force .\.codex\repo-reviewer.override.md <repo>\.codex\repo-reviewer.override.md
```

### Mac Terminal

```bash
mkdir -p <repo>/.codex
cp ./.codex/repo-reviewer.override.md <repo>/.codex/repo-reviewer.override.md
```

## Behavior Skill

Saat dipakai untuk review, skill ini akan:

1. mencari local rules dan override project
2. mengeksplor repo dulu
3. merangkum konteks repo yang dipakai
4. baru memberi review

Prioritas review:

- bug
- regression risk
- security risk
- performance risk
- missing tests

Skill ini tidak fokus pada style saja. Style hanya dibahas kalau:

- bertentangan dengan pola dominan repo
- berisiko menimbulkan bug atau maintainability issue nyata

## File Yang Dibaca Saat Audit Repo

Jika ada, skill akan memprioritaskan file seperti:

- `.codex/repo-reviewer.override.md`
- `.codex/review-profile.md`
- `AGENTS.md`
- `CLAUDE.md`
- `README.md`
- `CONTRIBUTING.md`
- `docs/`
- config test/build/deploy/CI

## Cara Pakai

Contoh prompt:

```text
Pakai repo-aware-reviewer untuk review perubahan ini.
Audit repo dulu sebelum kasih finding.
```

```text
Gunakan repo-aware-reviewer untuk analisis repo ini dulu,
lalu review implementasi auth service.
Kalau konteks kurang, bilang asumsi yang kamu pakai.
```

```text
Review PR ini sebagai repo-aware reviewer.
Fokus ke bug, regression, security, perf, dan missing tests.
```

## Checklist Pendukung

Checklist eksplor repo ada di:

- `repo-aware-reviewer/references/repo-exploration-checklist.md`

Template override lokal ada di:

- `repo-aware-reviewer/templates/project-override.template.md`

Contoh penggunaan ada di:

- `repo-aware-reviewer/examples/usage.md`

## Rekomendasi Praktis

- Simpan skill secara global sekali saja.
- Taruh override lokal di tiap repo yang penting.
- Isi override terutama untuk area sensitif, boundary, test command, dan tradeoff yang sengaja dipilih tim.
- Jika repo punya aturan tambahan, letakkan juga di `.codex/` agar reviewer membacanya lebih awal.

## Ringkasnya

- global reusable: `repo-aware-reviewer/`
- per-project local context: `.codex/repo-reviewer.override.md`
- hasil review: lebih selaras dengan codebase, bukan reviewer generik
