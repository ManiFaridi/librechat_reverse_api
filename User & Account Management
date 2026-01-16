1️⃣ User & Account Management (Self)
Category

User Profile

Endpoint

GET /api/user

curl command
curl -X GET http://157.90.81.209:3080/api/user \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Returns the currently authenticated user’s profile information such as ID, name, username, email, roles, and preferences.

Category

User Profile

Endpoint

PATCH /api/user

curl command
curl -X PATCH http://157.90.81.209:3080/api/user \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Updated",
    "username": "john_updated"
  }'

Explanation

Updates the authenticated user’s profile fields. Only provided fields are modified. Returns updated user data.

Category

User Account

Endpoint

POST /api/user/delete

curl command
curl -X POST http://157.90.81.209:3080/api/user/delete \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Deletes the authenticated user’s own account. This is irreversible and may require recent authentication.

2️⃣ Admin User Management (Admin Only)
Category

Admin – Users

Endpoint

GET /api/users

curl command
curl -X GET http://157.90.81.209:3080/api/users \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE"

Explanation

Returns a list of all users in the system for administrative overview.

Category

Admin – Users

Endpoint

POST /api/users

curl command
curl -X POST http://157.90.81.209:3080/api/users \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Admin Created",
    "email": "jane.created@example.com",
    "password": "TempPassword123!",
    "role": "user"
  }'

Explanation

Creates a new user account as an admin. Often used for invited or pre-created accounts.

Category

Admin – Users

Endpoint

GET /api/users/{id}

curl command
curl -X GET http://157.90.81.209:3080/api/users/USER_ID_HERE \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE"

Explanation

Fetches detailed information about a specific user by ID.

Category

Admin – Users

Endpoint

PATCH /api/users/{id}

curl command
curl -X PATCH http://157.90.81.209:3080/api/users/USER_ID_HERE \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "role": "admin",
    "isDisabled": false
  }'

Explanation

Allows admins to modify another user’s account, such as roles, permissions, or disabling access.

Category

Admin – Users

Endpoint

DELETE /api/users/{id}

curl command
curl -X DELETE http://157.90.81.209:3080/api/users/USER_ID_HERE \
  -H "Authorization: Bearer ADMIN_JWT_TOKEN_HERE"

Explanation

Deletes a user account from the system. Returns 204 No Content on success.

3️⃣ API Keys Management
Category

API Keys

Endpoint

GET /api/keys

curl command
curl -X GET http://157.90.81.209:3080/api/keys \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Lists the authenticated user’s API keys with metadata such as name, creation date, and last usage (keys may be masked).

Category

API Keys

Endpoint

POST /api/keys

curl command
curl -X POST http://157.90.81.209:3080/api/keys \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-test-api-key"
  }'

Explanation

Creates a new API key for programmatic access. The full key value is typically shown only once.

Category

API Keys

Endpoint

DELETE /api/keys/{name}

curl command
curl -X DELETE http://157.90.81.209:3080/api/keys/my-test-api-key \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Revokes a specific API key by name or ID.

Category

API Keys

Endpoint

DELETE /api/keys?all=true

curl command
curl -X DELETE "http://157.90.81.209:3080/api/keys?all=true" \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Revokes all API keys belonging to the authenticated user.
