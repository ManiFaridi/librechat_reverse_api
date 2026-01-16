

**Base URL**

```
http://157.90.81.209:3080
```

Conventions:

* `JWT_TOKEN_HERE` → valid JWT access token
* `PRESET_ID_HERE` → preset ID
* `PROMPT_ID_HERE` → prompt ID
* `GROUP_ID_HERE` → prompt group ID
* All endpoints **require authentication**

---

## 1️⃣ Presets (Conversation Presets)

---

### Category

Presets

### Endpoint

**GET /api/presets**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/presets \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Lists all saved conversation presets for the authenticated user. Presets include model settings and default system prompts.

---

### Category

Presets

### Endpoint

**POST /api/presets** (create or update)

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/presets \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "GPT-4 Coding Assistant",
    "model": "gpt-4o",
    "endpoint": "openai",
    "systemPrompt": "You are an expert software engineer.",
    "temperature": 0.2,
    "maxTokens": 2048
  }'
```

### Explanation

Creates a new preset or updates an existing one (if an ID is included). Presets are used to quickly start chats with predefined settings.

---

### Category

Presets

### Endpoint

**POST /api/presets** (update existing preset)

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/presets \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "PRESET_ID_HERE",
    "temperature": 0.1
  }'
```

### Explanation

Updates an existing preset by ID. Only provided fields are modified.

---

### Category

Presets

### Endpoint

**DELETE /api/presets**

### curl command

```bash
curl -X DELETE http://157.90.81.209:3080/api/presets \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "presetId": "PRESET_ID_HERE"
  }'
```

### Explanation

Deletes a preset by ID. Some versions use `/api/presets/delete`.

---

## 2️⃣ Prompts (Standalone)

---

### Category

Prompts

### Endpoint

**GET /api/prompts**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/prompts \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Lists all standalone custom prompts created by the authenticated user.

---

### Category

Prompts

### Endpoint

**POST /api/prompts**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/prompts \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Bug Fix Prompt",
    "content": "Analyze the code and suggest a fix for any bugs.",
    "tags": ["debug", "code"]
  }'
```

### Explanation

Creates a new custom prompt. The prompt can be standalone or later added to a group.

---

### Category

Prompts

### Endpoint

**PATCH /api/prompts/{promptId}**

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/prompts/PROMPT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Review the code and propose a robust bug fix."
  }'
```

### Explanation

Edits the text or metadata of an existing prompt.

---

### Category

Prompts

### Endpoint

**DELETE /api/prompts/{promptId}**

### curl command

```bash
curl -X DELETE http://157.90.81.209:3080/api/prompts/PROMPT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Deletes a saved prompt template.

---

## 3️⃣ Prompt Groups

---

### Category

Prompt Groups

### Endpoint

**GET /api/prompts/groups**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/prompts/groups \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Returns all prompt groups with their contained prompts, grouped by category.

---

### Category

Prompt Groups

### Endpoint

**GET /api/prompts/groups/{groupId}**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/prompts/groups/GROUP_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Fetches details of a specific prompt group, including all prompts in the group.

---

### Category

Prompt Groups

### Endpoint

**POST /api/prompts/groups**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/prompts/groups \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Code Review Prompts",
    "description": "Prompts for reviewing and improving code quality"
  }'
```

### Explanation

Creates a new prompt group to organize prompt templates.

---

### Category

Prompt Groups

### Endpoint

**PATCH /api/prompts/groups/{groupId}**

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/prompts/groups/GROUP_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Advanced Code Review Prompts"
  }'
```

### Explanation

Updates a prompt group’s metadata (such as name).
In newer versions, input is strictly validated.

---

## 4️⃣ Common Errors & Notes

* **400 Bad Request**

  * Duplicate preset or prompt names
  * Prompt content too long
  * Invalid group updates
* **404 Not Found**

  * Prompt or group does not exist
* **201 Created**

  * Preset, prompt, or group successfully created
* **204 No Content**

  * Prompt or preset deleted

---
