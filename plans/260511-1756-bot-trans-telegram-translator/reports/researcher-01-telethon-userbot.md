# Telethon Userbot Implementation Research
**Date:** 2026-05-11 | **Researcher:** Telethon Bot Translation  
**Purpose:** Technical foundations for bot-trans userbot architecture

---

## 1. QR Login Flow & 2FA Handling

**QR Generation:**
- Use `qr_login = await client.qr_login()` — returns QR object
- Render via `qr_login.url` to embed in QR code generator (URL → image)
- Call `await qr_login.wait()` to block until user scans

**2FA Exception Handling:**
```python
try:
    await qr_login.wait()
except SessionPasswordNeededError:
    # User has 2FA enabled
    password = await prompt_user_for_password()  # Via Bot API bot
    await client.sign_in(password=password)
```

**External Onboarding Flow:**
- QR login bot generates QR, embeds in message
- User scans on Telegram mobile
- If 2FA needed, prompt user via bot chat `/enter2fa <password>`
- Pass password to userbot session handler
- Store session string after success

---

## 2. StringSession & Encryption

**Export/Import:**
```python
from telethon.sessions import StringSession

# After login, export
session_str = StringSession.save(client.session)

# On reload, import
session = StringSession(session_str)
client = TelegramClient(session, api_id, api_hash)
```

**Encryption with Fernet (cryptography):**
```python
from cryptography.fernet import Fernet

key = Fernet.generate_key()  # Store securely in env var
cipher = Fernet(key)

encrypted_session = cipher.encrypt(session_str.encode())
# Save encrypted_session to disk/DB

decrypted_session = cipher.decrypt(encrypted_session).decode()
```

**Best Practice:** Never commit plaintext sessions. Use env var for key, encrypt at rest.

**Logout:**
```python
await client.log_out()  # Invalidates session server-side
```

---

## 3. Custom Emoji / Premium Emoji

**Incoming Messages:**
```python
from telethon.tl.types import MessageEntityCustomEmoji

# In message.entities:
for entity in message.entities:
    if isinstance(entity, MessageEntityCustomEmoji):
        document_id = entity.document_id  # ID of custom emoji sticker
        offset = entity.offset
        length = entity.length
```

**Sending Custom Emoji (Premium Account ONLY):**
```python
await client.send_message(
    channel,
    "Text with custom emoji 👍",
    formatting_entities=[
        MessageEntityCustomEmoji(offset=19, length=2, document_id=12345)
    ]
)
```

**Key Constraint:**
- ✅ Premium userbot CAN send custom emoji
- ❌ Bot API CANNOT (bots cannot be Premium)
- Format: messageEntityCustomEmoji wraps exactly one emoji in alt text

---

## 4. Entity Offset Remapping on Translation

**UTF-16 Code Units:** Offsets use UTF-16 encoding, not byte/char indices. Emojis = 2 units.

**Strategies:**

1. **Placeholder Tokens:** Replace entities with `[ENTITY_0]` markers before translation, re-insert after
2. **Segment Translation:** Split by entities, translate each segment independently, recalculate offsets
3. **Anchor Anchoring:** Track entity "anchors" (words before/after), relocate after translation

**Recommended:** Segment approach — translate text parts only, preserve entity spans:
```python
def translate_with_entities(text, entities, translate_fn):
    segments = []
    last_end = 0
    for entity in sorted(entities, key=lambda e: e.offset):
        segments.append(text[last_end:entity.offset])  # Translate
        segments.append(text[entity.offset:entity.offset+entity.length])  # Keep
        last_end = entity.offset + entity.length
    segments.append(text[last_end:])  # Translate
    # Translate text segments, recalculate offsets based on new lengths
```

---

## 5. Listening for Channel Posts

```python
from telethon import events

@client.on(events.NewMessage(chats=source_channel_id))
async def handler(event):
    message = event.message
    # Check if media/album
    if message.grouped_id:  # Part of album
        # Fetch full album via get_messages()
        pass
    # Forward or re-send with translation
```

**Media Groups:** Messages with `grouped_id` are part of album. Fetch all via `client.get_messages(channel, ids=...)`.

---

## 6. Sending to Multiple Channels with Delay

```python
import asyncio

async def send_to_channels(channels, text, entities, media=None):
    for i, channel in enumerate(channels):
        if i > 0:
            await asyncio.sleep(2)  # Delay between sends (prevent flood)
        await client.send_message(
            channel,
            text,
            formatting_entities=entities,
            file=media
        )
```

---

## 7. Flood/Rate Limits & Account Safety

**FloodWaitError (Code 420):** Automatic retry sleep for errors < 60s (configurable via `TELETHON_FLOOD_SLEEP_THRESHOLD`).

**Risk Mitigation:**
- ✅ Use delays between channel sends (2–3s minimum)
- ✅ Cache channel info (ID, access_hash) — avoid repeated fetches
- ✅ Don't spam rapid requests on same entity
- ✅ Avoid VoIP phone numbers
- ❌ Never disable error handling or force retries

**Account Banning:** Third-party libs banned if patterns match spam behavior. Legitimate use (1 post per 2–3s across 9 channels) should be safe.

---

## 8. List Admin Channels

```python
async def list_admin_channels():
    dialogs = await client.get_dialogs()
    admin_channels = []
    for dialog in dialogs:
        if hasattr(dialog.entity, 'creator_id'):  # User is creator
            admin_channels.append(dialog)
    return admin_channels
```

---

## Unresolved Questions

1. **QR timeout:** How long does `qr_login.wait()` block before timeout? Docs silent on TTL.
2. **2FA via external bot:** Can a Bot API bot reliably prompt and relay 2FA password to userbot? (Assumes secure channel.)
3. **Custom emoji fallback:** If translated text length ≠ original, offset shift for emoji — does remapping handle surrogate pairs correctly?
4. **Album consistency:** If one photo in album fails to send to a channel, is entire album skipped or partial sent?
5. **Flood threshold config:** Can `TELETHON_FLOOD_SLEEP_THRESHOLD` be set per-client or only env var?

---

## Sources

- [Telethon QR Login Issue #3665](https://github.com/LonamiWebs/Telethon/issues/3665)
- [Telethon Client Documentation](https://docs.telethon.dev/en/stable/modules/client.html)
- [Telethon Session Files Concepts](https://docs.telethon.dev/en/stable/concepts/sessions.html)
- [Telethon MessageEntityCustomEmoji](https://tl.telethon.dev/constructors/message_entity_custom_emoji.html)
- [Telegram Custom Emoji API](https://core.telegram.org/api/custom-emoji)
- [Telethon FAQ on Bans and Rate Limits](https://docs.telethon.dev/en/stable/quick-references/faq.html)
- [Entity Offset UTF-16 Handling (python-telegram-bot)](https://github.com/python-telegram-bot/python-telegram-bot/issues/4319)
- [Fernet Encryption Documentation](https://cryptography.io/en/latest/fernet/)
