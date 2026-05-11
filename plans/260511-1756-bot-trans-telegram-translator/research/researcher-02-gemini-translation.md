# Google Gemini Translation Research

## 1. SDK Setup & Model Selection

**Install:** `pip install google-genai` (official GA library as of May 2025; legacy `google-generativeai` now deprecated)

**Client init:**
```python
from google import genai

client = genai.Client(api_key=os.getenv('GEMINI_API_KEY'))

# Recommended model for translation
response = client.models.generate_content(
    model='gemini-2.5-flash',
    contents='Translate to Spanish: Hello world',
    config=genai.types.GenerateContentConfig(
        system_instruction='You are a professional translator. Preserve all emoji, markdown, URLs, and formatting exactly.'
    )
)
print(response.text)
```

**Model choice:** `gemini-2.5-flash` — fast (sub-second latency), cheap (~$0.075/M input tokens), multilingual, best for repeated translation batches.

---

## 2. Translation Prompt Design

**System instruction** (placed once, reused across languages):
```
You are a professional translator. Rules:
- Translate ONLY the text content, nothing else.
- Preserve ALL emoji in their exact original positions.
- Keep markdown (**, __, etc), URLs, @mentions, numbers unchanged.
- Do NOT add commentary, explanations, or extra text.
- Output ONLY the translated text.
```

**Per-language prompt:**
```
Translate to [LANG_NAME]: [TEXT]
```

**Example:** Translate Vietnamese "**Hôm nay** 📈 trading tốt" → 
- Chinese: "**今天** 📈 交易不错"
- Spanish: "**Hoy** 📈 trading fue bueno"

---

## 3. Entity Preservation Strategy (RECOMMENDED)

**Best approach: Placeholder + map-back**

Steps:
1. Extract Telegram entities (bold spans, links, custom emoji) from UTF-16 offsets
2. Replace each entity span with unique placeholder `〔E1〕`, `〔E2〕`, etc.
3. Translate placeholder-safe text
4. Replace placeholders back with original entities, recompute UTF-16 offsets

**Rationale:**
- Gemini respects placeholders → emoji/formatting stay in place
- No length mismatches → offsets predictable
- Simpler than re-detection or structured JSON overhead

```python
# Pseudocode
entities = extract_entities(text, entities_list)  # from Telegram API
safe_text = text
placeholder_map = {}

for i, entity in enumerate(sorted(entities, key=lambda e: e.offset, reverse=True)):
    placeholder = f'〔E{i}〕'
    entity_text = text[entity.offset:entity.offset+entity.length]
    placeholder_map[placeholder] = (entity_text, entity)
    safe_text = safe_text[:entity.offset] + placeholder + safe_text[entity.offset+entity.length:]

translated = translate(safe_text)  # Gemini call
# Replace placeholders back, recompute offsets
```

---

## 4. RTL Handling (Persian/Farsi)

**Concerns:** Mixing LTR tokens (URLs `http://...`, @mentions, numbers) inside RTL text breaks visual order.

**Approach:**
- Wrap URLs/numbers with Unicode bidi isolators: `FSI` (0x2068) + LTR content + `PDI` (0x2069)
- Gemini preserves these → correct visual rendering in Telegram
- Example: `سلام FSI@username PDI کامل` renders correctly

```python
import unicodedata

def add_bidi_isolators(text, lang='fa'):
    """Wrap LTR sequences in RTL text with FSI/PDI."""
    if lang not in ['fa', 'ar']:  # RTL languages
        return text
    
    # Simple: wrap detected URLs/emails with FSI...PDI
    # Regex: detect `https://...` or `@user`, wrap with ⁨ (FSI) + content + ⁩ (PDI)
    import re
    pattern = r'(https?://[^\s]+|@\w+|\d+)'
    return re.sub(pattern, r'⁨\1⁩', text)
```

---

## 5. Batching Strategy

**Recommend: One call per language** (not all 9 in one call)

**Why:**
- Simpler prompt → fewer errors
- Per-language LLM routing → better quality
- Easier retry/caching logic
- ~40-50ms per call; 9 languages = 360-450ms total (acceptable)

**Caching identical source text:**
```python
cache = {}
def translate_all_langs(source_text):
    if source_text in cache:
        return cache[source_text]
    
    result = {}
    for lang_code, lang_name in LANGUAGES.items():
        result[lang_code] = translate_single(source_text, lang_name)
    
    cache[source_text] = result
    return result
```

---

## 6. Rate Limits & Cost

**Free tier (Gemini 2.5 Flash):**
- 15 requests/min, 32k tokens/day
- For high-volume: upgrade to paid

**Paid tier:**
- Input: ~$0.075/M tokens
- Output: ~$0.30/M tokens (4x input cost)
- 1M tokens ≈ 100k-200k messages, ~$7.50 daily budget = 1M+ messages

**Retry/backoff:**
```python
import time
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10)
)
def translate_with_retry(text, lang):
    try:
        return client.models.generate_content(...)
    except Exception as e:
        if '429' in str(e) or '503' in str(e):
            raise  # Trigger retry
        raise
```

---

## 7. Structured Output (Optional, for Complex Mapping)

If placeholder approach needs confirmation that Gemini placed them correctly:

```python
schema = {
    'type': 'object',
    'properties': {
        'translated_text': {'type': 'string'},
        'placeholders_count': {'type': 'integer'}
    },
    'required': ['translated_text', 'placeholders_count']
}

response = client.models.generate_content(
    model='gemini-2.5-flash',
    contents=f'Translate to {lang}: {safe_text}',
    config=genai.types.GenerateContentConfig(
        system_instruction='...',
        response_mime_type='application/json',
        response_json_schema=schema
    )
)
result = json.loads(response.text)
translated = result['translated_text']
```

**Skip structured output for this project** — simple `.text` extraction is sufficient.

---

## Summary

| Aspect | Decision |
|--------|----------|
| SDK | `google-genai` (GA) |
| Model | `gemini-2.5-flash` |
| Entity preservation | Placeholder replacement + map-back |
| Batching | 1 call/language |
| RTL (Persian) | FSI/PDI bidi isolators around LTR tokens |
| Cost | ~$0.001 per 9-language batch |

---

## Unresolved Questions

- **Telegram custom emoji translation?** Custom emoji (`:custom_emoji:`) are unique IDs, not translatable. Preserve as-is?
- **Newline handling?** Preserve `\n` in formatted message chunks, or let Gemini reflow?
- **Stress-test latency?** 9 parallel lang calls vs sequential — benchmark needed?
