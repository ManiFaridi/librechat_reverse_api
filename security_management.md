

**Base URL**

```
http://157.90.81.209:3080
```

Conventions:

* `ADMIN_JWT_TOKEN_HERE` → JWT of an **admin user**
* `USER_ID_HERE` → target user ID
* ⚠️ = admin / sensitive operation
* All endpoints below **require admin privileges**

---

## 1️⃣ User Role & Permission Management

---

### Category

Administration / Users

### Endpoint

**PATCH /api/users/{id}** (set roles / permissions)

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/users/USER_ID_HERE \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "role": "admin",
    "permissions": ["manage_agents", "view_metrics"]
  }'
```

### Explanation

Promotes or updates a user’s roles and permissions (e.g., user → admin, or granting agent management rights).
Returns updated user data.

---

## 2️⃣ System Settings (Admin Config)

---

### Category

Administration / Config

### Endpoint

**PATCH /api/config** ⚠️

### curl command

```bash
curl -X PATCH http://157.90.81.209:3080/api/config \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "allowRegistration": false,
    "rateLimit": {
      "requestsPerMinute": 120
    }
  }'
```

### Explanation

Updates **global system settings** such as:

* enabling/disabling open registration
* adjusting rate limits
  Returns updated configuration snapshot.
  (Availability depends on deployment; not all instances expose this endpoint.)

---

## 3️⃣ Audit Logs & Security Monitoring

---

### Category

Administration / Security

### Endpoint

**GET /api/admin/logs** ⚠️

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/admin/logs \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE"
```

### Explanation

Returns recent **audit or security logs**, such as login events, admin actions, or system warnings.
Only available if audit logging is enabled.

---

## 4️⃣ Admin Statistics

---

### Category

Administration / Stats

### Endpoint

**GET /api/admin/stats** ⚠️

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/admin/stats \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE"
```

### Explanation

Returns aggregated system statistics, such as:

* total users
* total conversations
* token usage
* message counts
  Used for monitoring and reporting.

---

## 5️⃣ Backup & Restore (Danger Zone)

---

### Category

Administration / Backup

### Endpoint

**POST /api/admin/backup** ⚠️🔥

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/admin/backup \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE"
```

### Explanation

Triggers a **system backup** (database and/or files, depending on config).
Returns a success message or backup reference.
⚠️ Use with caution in production.

---

### Category

Administration / Restore

### Endpoint

**POST /api/admin/import** ⚠️🔥

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/admin/import \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE" \
  -F "file=@/path/to/backup-file.zip"
```

### Explanation

Restores system state from a backup file.
⚠️ Highly destructive if misused. Usually restricted or disabled in production.

---

## 6️⃣ Security & Access Notes

* 🔐 **Always restrict admin endpoints**

  * Require verified admin role
  * Never expose to public clients
* 🧯 Some admin features:

  * may be **disabled**
  * may be **config-file only**
  * may exist under different routes depending on version
* ❌ Missing admin rights → `403 Forbidden`

---

