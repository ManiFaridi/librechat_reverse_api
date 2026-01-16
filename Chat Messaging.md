
**Base URL**

```
http://157.90.81.209:3080
```

Conventions:

* `JWT_TOKEN_HERE` → valid JWT access token
* `CONVO_ID_HERE` → conversationId (optional for `/send`)
* `MESSAGE_ID_HERE` → user messageId
* `CF_TOKEN_HERE` → Cloudflare Turnstile token (only if enabled)

---

## 1️⃣ Chat Messaging (Generic)

---

### Category

Chat Messaging

### Endpoint

**POST /api/send**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/send \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello! Can you explain how JWT authentication works?",
    "conversationId": "CONVO_ID_HERE",
    "userRole": "user",
    "cfToken": "CF_TOKEN_HERE"
  }'
```

### Explanation

Sends a user message to the assistant.

* If `conversationId` is omitted, a **new conversation** is created automatically.
* Returns the assistant’s response and message metadata.
* May stream responses depending on server configuration.

---

### Category

Chat Messaging

### Endpoint

**POST /api/retry**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/retry \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "messageId": "MESSAGE_ID_HERE",
    "userRole": "user",
    "cfToken": "CF_TOKEN_HERE"
  }'
```

### Explanation

Regenerates the assistant’s response for the **last user message**.
Used when the user clicks “Retry” or “Regenerate response”.

---

## 2️⃣ Model-Specific Messaging (`/api/ask/*`)

These routes explicitly target a provider.
Payloads are similar to `/api/send`, but routing is manual.

---

### Category

Chat Messaging – OpenAI

### Endpoint

**POST /api/ask/openai**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/ask/openai \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Summarize the theory of relativity in simple terms.",
    "conversationId": "CONVO_ID_HERE"
  }'
```

### Explanation

Sends a message explicitly through **OpenAI models**.
Fails if OpenAI API keys are not configured.

---

### Category

Chat Messaging – Anthropic

### Endpoint

**POST /api/ask/anthropic**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/ask/anthropic \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Explain recursion with an example.",
    "conversationId": "CONVO_ID_HERE"
  }'
```

### Explanation

Routes the message to **Anthropic Claude** models.

---

### Category

Chat Messaging – Google

### Endpoint

**POST /api/ask/google**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/ask/google \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What are the benefits of functional programming?",
    "conversationId": "CONVO_ID_HERE"
  }'
```

### Explanation

Uses Google AI models (PaLM / Vertex AI), if configured.

---

### Category

Chat Messaging – Custom Provider

### Endpoint

**POST /api/ask/custom**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/ask/custom \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Respond as a senior backend architect.",
    "conversationId": "CONVO_ID_HERE"
  }'
```

### Explanation

Routes the message to a **custom AI endpoint** defined in `librechat.yaml`.

---

## 3️⃣ Abort / Stop Generating

---

### Category

Chat Messaging Control

### Endpoint

**POST /api/ask/openai/abort**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/ask/openai/abort \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "conversationId": "CONVO_ID_HERE"
  }'
```

### Explanation

Stops an **in-progress** OpenAI response (used for “Stop generating”).
If no generation is active, the server may return `400` or silently ignore.

---

### Category

Chat Messaging Control

### Endpoint

**POST /api/ask/anthropic/abort**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/ask/anthropic/abort \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "conversationId": "CONVO_ID_HERE"
  }'
```

### Explanation

Cancels an active Anthropic (Claude) generation request.

---

## 4️⃣ Notes & Common Errors

* **400 Bad Request**

  * Missing `cfToken` when CAPTCHA is required
  * Missing `message` or `messageId`
* **401 Unauthorized**

  * Missing or invalid JWT
* **500 Internal Server Error**

  * AI provider failure
  * Missing provider API key (e.g. “Missing API Key for Mistral”)

---

If you want next, I can:

* 🧪 Create a **full end-to-end test flow** (send → retry → fork → abort)
* 📦 Bundle **everything into a Postman collection**
* 📘 Generate a **clean OpenAPI / Swagger spec**
* 🧵 Provide **streaming vs non-streaming test examples**

You’re building a very solid API reference 👌
