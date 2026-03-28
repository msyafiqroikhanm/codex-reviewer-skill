# Repo Exploration Checklist

Checklist ini dipakai sebelum review supaya agent memahami kebiasaan repo, bukan sekadar menilai potongan code secara generik.

## 1. Repo Shape

Cari tahu:

- project type: app, library, monorepo, service, CLI, infra
- package manager dan build system
- bahasa utama dan framework utama
- folder root yang penting
- apakah ada workspace, packages, apps, services, libs, modules

Pertanyaan:

- Entry point utama ada di mana?
- Boundary antar package atau module seperti apa?
- Folder mana yang bersifat public API vs internal?

## 2. Architecture

Pahami:

- layer utama
- data flow
- dependency direction
- integration points
- cross-cutting concerns seperti auth, config, logging, cache, queue

Cari bukti dari:

- README
- docs architecture
- dependency manifests
- folder structure
- naming folder dan module
- wiring code di composition root

## 3. Naming Conventions

Amati:

- nama file: kebab-case, snake_case, PascalCase
- nama class/type/interface/function
- istilah domain yang konsisten
- suffix/prefix umum seperti `service`, `controller`, `repo`, `adapter`, `util`

Tujuan:

- reviewer harus mengikuti idiom repo
- jangan menyarankan rename yang bertentangan dengan pola dominan

## 4. Style And Patterns

Amati pola dominan:

- functional vs OOP
- dependency injection vs direct import
- error handling style
- async handling style
- validation strategy
- state management
- config loading
- logging dan observability

Periksa:

- formatter/linter config
- contoh file yang dianggap canonical di area terkait
- test style yang dominan

## 5. Module Boundaries

Pahami:

- apakah ada rule eksplisit soal import path
- package mana yang boleh depend ke package lain
- area yang sensitif terhadap cyclic dependency
- boundary domain, feature, dan infra

Red flags saat review:

- melompati abstraction layer yang biasa dipakai
- import dari internal/private module yang mestinya tidak diekspos
- coupling baru lintas boundary yang tidak sejalan dengan pola repo

## 6. Testing Workflow

Cari:

- test runner utama
- lokasi test
- naming test file
- integration vs unit vs e2e strategy
- command test penting
- fixture/mock conventions

Pertanyaan:

- Perubahan ini seharusnya dites di level apa?
- Repo biasanya menaruh regression test di mana?
- Apakah ada snapshot, contract, atau e2e suite yang relevan?

## 7. Build And Deployment

Cari:

- command build
- runtime target
- containerization
- CI pipeline
- deploy manifest
- migration step bila ada

Evaluasi risk:

- apakah perubahan bisa lolos test lokal tapi gagal build
- apakah ada env/config coupling
- apakah ada risk pada startup, schema, bundling, packaging, atau rollout

## 8. Security And Performance Surface

Identifikasi area sensitif:

- auth/authz
- secret/config handling
- input validation
- serialization/deserialization
- query/database access
- external calls
- concurrency
- caching
- large payload path

Jangan over-rotate:

- hanya sorot security/perf issue yang realistis dalam konteks repo dan perubahan

## 9. Local Rules

Wajib cek jika ada:

- `.codex/repo-reviewer.override.md`
- `.codex/review-profile.md`
- `AGENTS.md`
- `CLAUDE.md`
- team docs atau contributing guide

Prioritas:

1. file lokal paling dekat ke area perubahan
2. override project `.codex/`
3. rule root repo
4. inferred convention dari codebase

## 10. Review Output Contract

Sebelum mengeluarkan finding, pastikan:

- finding berbasis konteks repo, bukan opini generik
- severity sesuai impact
- saran tidak menabrak pattern dominan repo
- test expectation sesuai workflow repo
- asumsi disebut jika evidencenya belum lengkap

## Minimum Context Bar

Kalau waktu terbatas, minimal kumpulkan:

- root manifests dan docs utama
- file local override/rules
- folder target dan sibling files yang serupa
- test config
- build or CI config

Baru setelah itu lanjut review.
