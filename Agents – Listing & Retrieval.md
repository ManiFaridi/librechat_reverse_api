

**Base URL**

```
http://157.90.81.209:3080
```

Conventions:

* `JWT_TOKEN_HERE` → valid access token
* `AGENT_ID_HERE` → agent ID returned from creation/listing
* All endpoints **require authentication**

---

## 1️⃣ Agents – Listing & Retrieval

---

### Category

Agents

### Endpoint

**GET /api/agents** (list own agents)

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/agents \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Returns the list of agents created by the authenticated user (default behavior when no filters are provided).

---

### Category

Agents

### Endpoint

**GET /api/agents** (shared & public agents)

### curl command

```bash
curl -X GET "http://157.90.81.209:3080/api/agents?sharedWithMe=true&public=true&search=research" \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Lists agents that are either **shared with the user**, **public**, or filtered by name/search term.

---

### Category

Agents

### Endpoint

**GET /api/agents/{agentId}**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/agents/AGENT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Fetches the full configuration of a specific agent, including prompt, model settings, tools, and permissions.

---

## 2️⃣ Agents – Creation

---

### Category

Agents

### Endpoint

**POST /api/agents**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/agents \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Backend Architecture Advisor",
    "description": "Helps design scalable backend systems",
    "prompt": "You are a senior backend architect. Provide clear, concise, production-ready guidance.",
    "modelConfig": {
      "endpoint": "openai",
      "model": "gpt-4o",
      "temperature": 0.3
    },
    "tools": ["web-search", "code-execution"],
    "visibility": "private"
  }'
```

### Explanation

Creates a new custom agent with predefined instructions, model settings, and allowed tools.
Returns `201` with the generated `agentId`.

---

## 3️⃣ Agents – Update & Sharing

---

### Category

Agents

### Endpoint

**PATCH /api/agents/{agentId}** (update configuration)

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/agents/AGENT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Senior Backend Advisor",
    "prompt": "Act as a principal backend engineer focused on performance and security.",
    "modelConfig": {
      "temperature": 0.2
    }
  }'
```

### Explanation

Updates an existing agent’s configuration. Only provided fields are modified.

---

### Category

Agents

### Endpoint

**PATCH /api/agents/{agentId}** (share or make public)

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/agents/AGENT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "visibility": "public"
  }'
```

### Explanation

Makes an agent public so other users can access it.

---

### Category

Agents

### Endpoint

**PATCH /api/agents/{agentId}** (attach knowledge files)

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/agents/AGENT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "files": ["FILE_ID_1", "FILE_ID_2"]
  }'
```

### Explanation

Associates uploaded files (from `/api/files`) with the agent’s knowledge base or context.

---

## 4️⃣ Agents – Deletion

---

### Category

Agents

### Endpoint

**DELETE /api/agents/{agentId}**

### curl command

```bash
curl -X DELETE http://157.90.81.209:3080/api/agents/AGENT_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Deletes an agent permanently. Only the owner (or an admin) may delete an agent. Returns `204 No Content`.

---

## 5️⃣ Common Notes & Errors

* **403 Forbidden**

  * Attempting to update/delete an agent you do not own
* **404 Not Found**

  * Agent does not exist or is not shared with you
* **201 Created**

  * Agent successfully created
* **200 OK**

  * Agent updated or retrieved

---

If you want, next I can:

* 🤖 Show **how to use an agent in `/api/send`**
* 📂 Add **file upload (`/api/files`) examples for agents**
* 🧪 Provide a **full agent lifecycle test flow**
* 📘 Generate a **complete Agents OpenAPI schema**

You now have a near-complete LibreChat backend reference 🔥
