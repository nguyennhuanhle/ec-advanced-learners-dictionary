# EC Advanced Learners' Dictionary

An offline English–English, English–Vietnamese and Vietnamese–English learner's dictionary for Windows and macOS, built from open data.
Từ điển Anh–Anh, Anh–Việt, Việt–Anh dùng offline trên Windows và macOS, dựng hoàn toàn từ dữ liệu mở.

**Download / Tải về:** in the [latest release](../../releases/latest): Windows installer (`…_x64-setup.exe`, Windows 10/11 64-bit)
and macOS disk image (`…_universal.dmg`, macOS 10.13 or later, Apple Silicon and Intel).
Bộ cài Windows và file `.dmg` cho Mac (chạy trên cả Mac chip M lẫn Mac Intel) đều ở bản phát hành mới nhất.

The installers are not code-signed yet. On Windows, if SmartScreen warns, choose *More info › Run anyway*. On a Mac, the first
time macOS blocks the app: open *System Settings › Privacy & Security* and click *Open Anyway* (the release notes cover the
"app is damaged" message too).
Bộ cài chưa ký số: Windows báo SmartScreen thì chọn *More info › Run anyway*; Mac chặn lần đầu thì vào
*Cài đặt hệ thống › Quyền riêng tư & Bảo mật* và bấm *Vẫn mở* (Open Anyway).

By Le Nguyen Nhu Anh (Lê Nguyễn Như Anh), [Edtech Corner](https://edtechcorner.com).

## Features

- 136,000+ English headwords and 116,000+ Vietnamese headwords; works fully offline, no account, sends nothing.
- Learner layer for the 20,000 most frequent words: simple definitions, guidewords, grammar codes, CEFR level per sense,
  examples with Vietnamese translations (drafted by AI from Wiktionary and always labelled **AI**). The full Wiktionary text is kept alongside.
- IPA (UK/US) with the system's text-to-speech voices (Windows or macOS), inflected forms (went → go), spelling suggestions, Vietnamese search with or without diacritics.
- Synonyms and opposites (Open English WordNet), real English–Vietnamese sentence pairs (Tatoeba), word origin, phrasal verbs and idioms.
- Word lists, history, CSV export (Excel / Anki / Quizlet), rich-text copy for Word; English or Vietnamese interface; light/dark; two colour schemes.

## Data sources

Wiktionary (English and Vietnamese editions, via Wiktextract / kaikki.org), Open English WordNet, CEFR-J Vocabulary Profile,
Octanove Vocabulary Profile, Tatoeba, ECDICT (frequency ranks and fallback IPA only). The full list with licences and attribution is in
[`pipeline/sources.toml`](pipeline/sources.toml) and on the app's About page.

## Licence

See [`LICENSE`](LICENSE). In short:

- **App** — © 2026 Le Nguyen Nhu Anh, Edtech Corner. Free of charge: you may install, use and share the unmodified installer free of charge;
  you may not sell it, remove its credits or distribute modified versions without permission. Provided "as is", without warranty.
  The name and logo belong to Edtech Corner. (The installer shows the same terms from `app/src-tauri/LICENSE.txt`.)
- **Dictionary data** — Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0), because most source data uses that licence;
  Tatoeba sentences CC BY 2.0 FR, Open English WordNet CC BY 4.0, ECDICT MIT. The app licence does not limit your rights under these data licences.

## Building from source

Requirements: Python 3.12, Node.js, Rust (stable), Windows (installer) or macOS (disk image).

```bash
python pipeline/fetch.py          # download the open sources (checksums in pipeline/sources.lock)
python pipeline/tier_stats.py     # rank the core 20,000 words
python pipeline/enrich.py prepare --top 20000   # batch plan for the core words (no AI call)
python pipeline/enrich.py run --workers 4       # optional: AI learner layer (needs agy, see below)
python pipeline/build_db.py       # build data/build/dict-core.sqlite
python pipeline/pack.py           # quality gate + data pack
python pipeline/pack.py --license-txt
npm --prefix app install
npm --prefix app run tauri build  # NSIS installer in app/src-tauri/target/release/bundle/nsis/
```

On a Mac (Xcode command line tools, plus `rustup target add aarch64-apple-darwin x86_64-apple-darwin`), with
`data/build/dict-core.sqlite` in place:

```bash
npm --prefix app run tauri build -- --target universal-apple-darwin --bundles dmg
# → app/src-tauri/target/universal-apple-darwin/release/bundle/dmg/; rename to ECALD_<version>_universal.dmg
```

The AI learner layer (`pipeline/enrich.py run`) needs the Antigravity CLI (`agy`) with access to Gemini. If you skip it, the
dictionary shows the Wiktionary text only, and the quality gate in `pack.py` (examples, Vietnamese meanings) will not pass.
