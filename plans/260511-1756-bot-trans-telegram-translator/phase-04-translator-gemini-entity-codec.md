# Phase 04 — Translator Core: Gemini Client, Entity Codec, 9-Locale Orchestration

## Context links
- Parent plan: [plan.md](plan.md)
- Depends on: [phase-01-scaffold-config-session-state.md](phase-01-scaffold-config-session-state.md) (`config`, `log`)
- Consumes: `SourcePost.text` + `SourcePost.entities` from [phase-03-listener-source-capture-dedupe.md](phase-03-listener-source-capture-dedupe.md)
- Used by: [phase-05-publisher-reconstruct-send.md](phase-05-publisher-reconstruct-send.md)
- Research: [research/researcher-02-gemini-translation.md](research/researcher-02-gemini-translation.md) (whole doc), [reports/researcher-01-telethon-userbot.md](reports/researcher-01-telethon-userbot.md) (§3, §4 UTF-16 offsets)

## Overview
- Date: 2026-05-11
- Description: Translate each source post into 9 languages while preserving formatting + emoji positions. Core technique (research-02 §3): replace every Telegram entity span with a unique placeholder token (`〔E1〕`, `〔E2〕`, …) before translating, send the placeholder-safe text to Gemini (`gemini-2.5-flash` via `google-genai`, one call per language), then map placeholders back to entities and recompute UTF-16 offsets/lengths on the translated string. For Farsi (`fa`), wrap LTR tokens (URLs, `@mentions`, bare numbers) with Unicode bidi isolators FSI (U+2068)/PDI (U+2069). Cache by source-text hash. Retry with exponential backoff on 429/503.
- Priority: P1
- Implementation status: pending
- Review status: not started

## Key insights
- `pip install google-genai`; `genai.Client(api_key=...)`; `client.models.generate_content(model='gemini-2.5-flash', contents=..., config=GenerateContentConfig(system_instruction=...))`; read `response.text`. (research-02 §1)
- Telegram entity offsets/lengths are UTF-16 code-unit counts, NOT Python str indices — emoji = 2 units, most BMP chars = 1, astral chars = 2. Must convert when slicing (`text.encode('utf-16-le')`) and when emitting offsets for the translated text. (research-01 §3/§4, research-02 §3)
- Placeholder strategy beats segment-translation here: Gemini reliably keeps the `〔En〕` tokens, no length-mismatch math during translation; we only recompute offsets once, at map-back. Replace spans from rightmost to leftmost so earlier offsets stay valid. (research-02 §3)
- Custom (premium) emoji entities: the placeholder also covers them — but the emoji's *visible alt char(s)* should be re-inserted as the placeholder's replacement text (so the translated message still shows the emoji glyph) and the entity carries the original `document_id`. Premium-emoji content is NOT translated (research-02 unresolved Q — preserve as-is). (research-02 §3)
- One call per language: simpler prompt, better routing, easier retry/cache; ~0.4-0.5s for 9 sequential calls — fine. (research-02 §5)
- RTL/Farsi: `re` over the translated (or pre-translation) text for `https?://\S+ | @\w+ | \b\d[\d.,]*\b`, wrap each with `⁨…⁩`. Apply on the *final* translated string so positions are stable. (research-02 §4)
- Free tier 15 rpm — paid recommended for volume; backoff handles transient 429/503. (research-02 §6)

## Requirements
**Functional**
- `bot_trans/gemini_client.py`:
  - `translate_text(text: str, lang_name: str) -> str` — one Gemini call; system instruction = the translator prompt (research-02 §2 — translate only, preserve emoji/markdown/URLs/numbers/the `〔En〕` placeholders, output only the translation, no commentary); user content = `f"Translate to {lang_name}:\n{text}"`.
  - Retry: up to 3 attempts, exponential backoff (1s→2s→4s, jitter) on errors whose string contains `429`/`503`/`RESOURCE_EXHAUSTED`/`UNAVAILABLE`; re-raise other errors immediately. Implement inline (no `tenacity` dep) or add `tenacity` — keep deps minimal, prefer inline.
  - Module-level `genai.Client` singleton built from `config.settings.GEMINI_API_KEY`.
- `bot_trans/entity_codec.py`:
  - `utf16_len(s) / utf16_slice(s, off, length)` helpers.
  - `to_placeholders(text: str, entities: list) -> tuple[str, list[PlaceholderRec]]` — for each entity (sorted by offset desc), compute its UTF-16 span, extract the original sub-text, pick replacement text (for custom emoji: the visible char(s); for everything else: the placeholder token itself OR keep the inner text? — decision: use the **placeholder token** for all entities; the token text is non-translatable and we re-insert original/desired text on the way back. For custom-emoji we re-insert the emoji glyph; for bold/link/etc. we re-insert the *translated inner text* — see step 4 below). Returns the placeholder-safe text + records (`token, entity, original_inner_text`).
  - `from_placeholders(translated: str, recs: list[PlaceholderRec]) -> tuple[str, list]` — find each `〔En〕` in `translated`, replace with the final inner text (translated inner text for formatting entities; original glyph for custom emoji), and build new entity objects with recomputed UTF-16 `offset`/`length` over the rebuilt string. Return `(final_text, new_entities)`.
  - `apply_bidi_isolators(text: str, locale: str) -> str` — if `locale in {'fa'}` (RTL), wrap LTR token matches with FSI/PDI.
  - **Inner-text handling note:** because bold/link/mention spans contain translatable words, the cleanest correct approach is: translate the *inner text of each formatting entity separately* (tiny extra Gemini calls) OR — KISS choice — keep formatting-entity inner text in the placeholder-safe string but tokenize only custom-emoji + URL-only entities, and let Gemini translate the visible words while the codec re-derives spans by re-locating the (now translated) anchor words. **Adopt the simplest robust variant: tokenize ALL entities; for formatting entities, also translate their inner text via the same `translate_text` (batched per post is fine) and re-insert; for `code`/`pre`/url-only/custom-emoji, re-insert verbatim.** Document this clearly in the module docstring.
- `bot_trans/translator.py`:
  - `class Translation`: `locale: str`, `lang_name: str`, `text: str`, `entities: list`.
  - `async def translate_post(text: str, entities: list) -> list[Translation]` — orchestrate: (1) `to_placeholders`; (2) for each of 9 `config.channels` locales: `translate_text(safe_text, lang_name)`; (3) `from_placeholders` → `apply_bidi_isolators` → `Translation`. Returns 9 `Translation`s (order matching `config.channels`).
  - `async def translate_all(post) -> list[Translation]` thin wrapper around `SourcePost`.
  - Cache: module-level `dict[str, list[Translation]]` keyed by `sha256(text + repr(entities-shape))`; cap size (e.g. 256 entries, FIFO). Skip Gemini entirely on cache hit.
  - If a post has empty/whitespace text (pure media) → return 9 `Translation`s with `text=""`, `entities=[]` (no Gemini calls) so the publisher still posts media.
  - Run the 9 calls **sequentially** (KISS; parallel is a noted future option).

**Non-functional**
- `gemini_client.py`, `entity_codec.py`, `translator.py` each < 200 lines — if `entity_codec` grows, split UTF-16 helpers into `utf16_offsets.py`.
- No mocks — real `google-genai` calls (tests in the testing phase will use a tiny real call or skip-if-no-key).
- Deterministic-ish: set Gemini `temperature` low (e.g. 0.2) for stable translations.

## Architecture
```
SourcePost.text + entities
        │
        ▼ entity_codec.to_placeholders   (rightmost-first span replacement; UTF-16 aware)
 safe_text + [PlaceholderRec...]
        │
        ▼  for locale in config.channels (9):
 gemini_client.translate_text(safe_text, lang_name)   ── google-genai → gemini-2.5-flash
        │
        ▼ entity_codec.from_placeholders  (re-insert inner text / emoji glyphs; recompute UTF-16 offsets)
 final_text + new_entities
        │
        ▼ entity_codec.apply_bidi_isolators(final_text, locale)   (fa only: FSI/PDI around LTR tokens)
        ▼
 Translation(locale, lang_name, text, entities)   ──►  publisher (phase 05)

cache: sha256(text + entities-shape) → [Translation x9]
retry: 429/503 → exp backoff x3
```

## Related code files
**Create**
- `bot_trans/gemini_client.py`
- `bot_trans/entity_codec.py` (+ `bot_trans/utf16_offsets.py` if split needed)
- `bot_trans/translator.py`

**Modify** — none.

## Implementation steps
1. `gemini_client.py`: build `genai.Client` singleton; implement `translate_text` with system instruction + low temperature; add inline retry/backoff for 429/503.
2. `entity_codec.py`: implement `utf16_len` / `utf16_slice` (encode `utf-16-le`, len//2, slice on units).
3. Implement `to_placeholders`: sort entities by `offset` descending; for each, slice original inner text (UTF-16), assign token `〔E{n}〕`, splice token into the string; record `(token, entity_type, document_id?, original_inner_text)`.
4. Implement `from_placeholders`: for each record decide final inner text — formatting entities (`bold/italic/text_url/mention_name/...`): translated inner text (translate the original inner text via `translate_text(inner, lang_name)`, cache those too); `code/pre`: verbatim; `url` (plain): verbatim; `custom_emoji`: original visible glyph(s). Replace each `〔En〕` occurrence with that inner text and, tracking running UTF-16 offset, emit a new entity object of the same class with recomputed `offset`/`length` (+ `document_id` for custom emoji, `url`/`user_id` for link/mention entities).
5. Implement `apply_bidi_isolators` for `fa` (regex over URLs/@mentions/numbers → wrap FSI…PDI). Important: applying this shifts offsets — so call it BEFORE `from_placeholders` on the *safe_text* won't work (placeholders); instead apply it last and then re-scan: simpler — apply bidi only to text *outside* entity spans, OR accept that for `fa` we run bidi on the final string and then re-run a lightweight offset re-validation. Decision: apply bidi inside `from_placeholders` per-segment (between placeholders), so offsets are computed once with isolators already in place. Document.
6. `translator.py`: `Translation` dataclass; `translate_post` orchestration over `config.channels`; cache dict with FIFO cap; empty-text short-circuit; `translate_all(post)` wrapper.
7. Tests/manual: feed a sample post with bold + a `t.me/...` link + a premium emoji; verify all 9 outputs keep the link, the bold span lands on the translated words, the emoji renders, and `fa` output has FSI/PDI around the link.

## Todo list
- [ ] `gemini_client.py` — `translate_text` + retry/backoff (429/503)
- [ ] `entity_codec.py` — UTF-16 helpers
- [ ] `to_placeholders` (rightmost-first, records)
- [ ] `from_placeholders` (re-insert inner text/emoji, recompute UTF-16 offsets, rebuild entity objects)
- [ ] `apply_bidi_isolators` for `fa` (FSI/PDI)
- [ ] `translator.py` — `Translation`, `translate_post`, cache (FIFO cap), empty-text short-circuit
- [ ] Sample-post manual verification across 9 locales
- [ ] All files < 200 lines

## Success criteria
- Given source text with bold, a `text_url` link, and a custom emoji, each of the 9 `Translation`s: (a) is in the target language, (b) keeps the link URL byte-identical and its entity covers the translated anchor text, (c) keeps the bold entity over the translated words, (d) keeps the custom-emoji entity with original `document_id` and a visible glyph.
- UTF-16 offsets in `Translation.entities` are correct (a round-trip through Telethon's `send_message(formatting_entities=...)` renders correctly — verified end-to-end in phase 06).
- `fa` output wraps URLs/@mentions/numbers in FSI/PDI.
- Re-translating identical source text is a cache hit (0 Gemini calls).
- Transient `429`/`503` triggers up to 3 backoff retries; other errors propagate.

## Risk assessment
- **Gemini drops/duplicates a `〔En〕` placeholder** → `from_placeholders` must detect a missing token: fallback = append the entity's inner text at end without formatting, log a warning, DM admin (phase 06). Don't crash.
- **UTF-16 vs codepoint offset bugs** → unit-test the helpers explicitly with emoji/astral chars before wiring.
- **Per-entity inner-text translation multiplies Gemini calls** → cap: only translate inner text for entities longer than ~2 chars and not `code/pre/url`; cache aggressively; accept the cost (research-02: ~$0.001/batch).
- **Rate limits on free tier** → README recommends paid key; backoff covers bursts.
- **Long posts → token cost / latency** → acceptable for channel posts; note as future concern (chunking).

## Security considerations
- `GEMINI_API_KEY` only from env; never logged.
- Source text is sent to Google's API — note in README/runbook (data-handling disclosure). No other PII beyond channel post content.
- No execution of model output as code; output only used as message text.

## Next steps
→ Phase 05 (publisher) consumes `Translation.text` + `Translation.entities` as `formatting_entities` and sends per locale. → Phase 06 wires `listener.on_post = lambda post: publish_all(translate_all(post))`.
