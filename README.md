# kiki-skills

Skill, knowledge, dan soul untuk agent-agent Bagusin.

## Struktur

- `skills/` — semua skill yang dipakai agent (satu folder per skill, berisi `SKILL.md` dan file pendukungnya).
- `agents/` — satu folder per agent. Setiap agent berisi:
  - `SOUL.md` — persona, nada, dan prinsip agent.
  - `knowledge/` — pengetahuan yang harus dikuasai agent.
  - `skills.md` — daftar skill dari folder `skills/` yang dipakai agent ini.

## Menambah agent baru

1. Buat folder `agents/<nama-agent>/`.
2. Isi `SOUL.md`, folder `knowledge/`, dan `skills.md` (contoh: `agents/_template/`).
3. Commit dan push.
