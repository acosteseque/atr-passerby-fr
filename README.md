# Awakening to Reality / *atr-passerby.com* — French Edition (`v4.2`)

> **Original works:** **John Tan (*Thusness* / *PasserBy*)** · https://atr-passerby.com/  
> **French translation (AI-assisted):** **Anthony Costeseque** — shared on a strictly **non-commercial** basis with John Tan’s kind permission, retaining original attribution and licences.  
> **Licences of original texts:** **CC BY-NC-ND 4.0** (Volumes I–II, IV–IX) · **CC BY-NC-SA 4.0** (Volume III, *Nāgārjuna’s Middle Way*, Sanskrit via GRETIL).  
> **Synchronized on English baseline:** **`2027-01-01`** · **`9` volumes**, **`207` unique articles** (`230` chapter slots), **`350` unique glossary entries** (`351` English terms), **`148` vector SVGs + `1` PNG**.


> **Note:** The 3 frozen ZIP archives (Markdown, EPUB, PDF) are available in the **GitHub Releases** tab (`SHA256SUMS.txt` checksums and release manifests are kept in `releases/`). *(Les 3 archives ZIP figées — Markdown, EPUB, PDF — sont disponibles dans l’onglet **GitHub Releases** ; les empreintes `SHA256SUMS.txt` et manifestes sont dans `releases/`.)*

---

## English — Quick Guide (Reading & Continuous AI/RAG Integration)

### Folder layout

- **`current/`** — Always holds the latest French edition, with **stable, version-free filenames** (so bookmarks, scripts, and sync jobs never break):
  - `epub/` — 9 reflowable **EPUB 3.2** books (0 validation errors).
  - `pdf/` — 9 **PDF proof books** (15 × 23 cm / 6 × 9 in, 0 errors, 0 missing glyphs).
  - `manifest.json` — Machine-readable index of all `207` unique articles with `url_en`, `title_en`, `title_fr`, `tomes`, `license`, `status`, `source_sha256`, and `fr_sha256`.
  - `changelog.md` — Release-by-release summary of exact changes.
  - `ai_corpus/` — **Deduplicated** corpus tailored for search engines / RAG / NotebookLM:
    - `articles/<slug>.md` — `207` unique Markdown files (**zero duplicates**; the 19 shared essays appear once each) with YAML frontmatter linking back to `https://atr-passerby.com/<slug>/`.
    - `corpus_fr.jsonl` — Pre-chunked by heading (`2669` JSONL records across the `207` unique articles, ready to embed).
    - `books_md/` — 9 assembled Markdown volumes (handy if an AI tool prefers fewer files, e.g. NotebookLM).
    - `glossary_fr.json` & `glossary_fr.md` — `350` unified French glossary entries (+ 2023 blog correspondence table).
  - `assets/` — `148` translated SVG diagrams + `1` PNG illustration (all relative links in `articles/` and `books_md/` resolve to `../../assets/...`).
  - `editorial_kit/` — French editorial conventions, canonical titles, and `ai_system_prompt_fr.md` (a compact drop-in prompt addendum so a multilingual assistant keeps doctrinal terms consistent, e.g. *surgir* vs *apparaître*).
- **`releases/`** — Frozen, timestamped ZIP archives + `SHA256SUMS.txt` (one subfolder per release).

### Recommended incremental RAG sync

1. Index **`current/ai_corpus/articles/`** (or **`corpus_fr.jsonl`**), **not** the 9 PDFs/EPUBs, so the 19 shared essays are never retrieved multiple times.
2. On each update, read `current/manifest.json` and compare `fr_sha256` against your stored index — only re-embed changed slugs.
3. Keep `url_en` as the canonical citation link (or switch cleanly to `url_fr_suggested` if the site later serves `/fr/<slug>/`).
4. Add `current/editorial_kit/ai_system_prompt_fr.md` to the French system prompt. If an article has `status: "pending_update"` (or is not yet present in French), fall back gracefully to the English source while applying the same glossary.
5. **Continuous sync & multilingual scaling:** designed to live directly in a **GitHub repository** (for automated pulls, diffs, and webhooks; binary ZIPs can also be mirrored as GitHub Releases) and/or mirrored to a synced Google Drive folder. The exact same layout can live under `es/`, `de/`, `zh/`, etc.

---

## Français — Guide rapide (lecture et mise à jour continue)

- **Pour lire :** ouvrez `current/epub/` (liseuses) ou `current/pdf/` (lecture / impression `15 × 23 cm`). Les noms de fichiers restent fixes d’une version à l’autre.
- **Pour l’indexation IA / RAG :** utilisez `current/ai_corpus/articles/` (`207` fichiers uniques, **zéro doublon**, `670 727` mots EN → `782 719` mots FR) ou `current/ai_corpus/corpus_fr.jsonl` (`2669` sections), avec `current/manifest.json` pour ne réindexer que les articles dont le `fr_sha256` a changé.
- **Pour la cohérence doctrinale d’un assistant multilingue :** injectez `current/editorial_kit/ai_system_prompt_fr.md` dans le prompt système français et appuyez-vous sur `current/ai_corpus/glossary_fr.json` (`350` termes).
- **Pour les archives figées :** voir `releases/` (3 archives ZIP + empreintes `SHA256SUMS.txt` par version).
- **Synchronisation différentielle :** lors d’une mise à jour, le script d’export ne réécrit que les fichiers modifiés (via comparaison SHA-256), ce qui permet une synchro rapide via **Git / GitHub** (canal recommandé pour les pulls automatisés), Google Drive ou `rclone sync`.
