1️⃣ Conversations
Category

Conversations

Endpoint

GET /api/convos (list)

curl command
curl -X GET "http://157.90.81.209:3080/api/convos?limit=25&isArchived=false&sortBy=updatedAt&sortDirection=desc" \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Lists the current user’s conversations. Supports pagination/filtering via query params (limit, isArchived, sortBy/sortDirection, etc.).

Category

Conversations

Endpoint

GET /api/convos (with cursor pagination + search/tags)

curl command
curl -X GET "http://157.90.81.209:3080/api/convos?cursor=NEXT_CURSOR_HERE&limit=25&search=project&tags=work,urgent" \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Lists conversations using cursor pagination and filters by title search + tags. (Exact param behavior may vary by version.)

Category

Conversations

Endpoint

GET /api/convos/{conversationId}

curl command
curl -X GET http://157.90.81.209:3080/api/convos/CONVO_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Fetches the full conversation details (including message list) if the convo belongs to the authenticated user.

Category

Conversations

Endpoint

POST /api/convos/update (rename)

curl command
curl -X POST http://157.90.81.209:3080/api/convos/update \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "arg": {
      "conversationId": "CONVO_ID_HERE",
      "title": "New Conversation Title"
    }
  }'

Explanation

Renames a conversation by updating its title.

Category

Conversations

Endpoint

POST /api/convos/archive (archive/unarchive)

curl command
curl -X POST http://157.90.81.209:3080/api/convos/archive \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "arg": {
      "conversationId": "CONVO_ID_HERE",
      "isArchived": true
    }
  }'

Explanation

Archives (or restores) a conversation. Use isArchived:false to unarchive.

Category

Conversations

Endpoint

DELETE /api/convos (delete one)

curl command
curl -X DELETE http://157.90.81.209:3080/api/convos \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "arg": {
      "conversationId": "CONVO_ID_HERE"
    }
  }'

Explanation

Deletes a single conversation. Designed to require an identifier to prevent accidental mass deletion.

Category

Conversations

Endpoint

DELETE /api/convos/all (delete all)

curl command
curl -X DELETE http://157.90.81.209:3080/api/convos/all \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Deletes all conversations for the authenticated user. Destructive; typically requires explicit confirmation in UI.

Category

Conversations

Endpoint

POST /api/convos/import (import from file)

curl command
curl -X POST http://157.90.81.209:3080/api/convos/import \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -F "file=@/path/to/conversations.json"

Explanation

Imports conversations from a JSON export file using multipart upload (file field).

Category

Conversations

Endpoint

POST /api/convos/fork (fork from a message)

curl command
curl -X POST http://157.90.81.209:3080/api/convos/fork \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "conversationId": "CONVO_ID_HERE",
    "messageId": "MESSAGE_ID_HERE"
  }'

Explanation

Creates a new conversation starting from a given message in an existing conversation (a “branch”). Payload shape can vary by version; this is a common minimal form.

Category

Conversations

Endpoint

POST /api/convos/duplicate (copy entire convo)

curl command
curl -X POST http://157.90.81.209:3080/api/convos/duplicate \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "conversationId": "CONVO_ID_HERE",
    "title": "Copy of Conversation (Optional)"
  }'

Explanation

Creates an exact duplicate of a conversation under a new conversationId.

Category

Conversations

Endpoint

GET /api/convos/gen_title/{conversationId}

curl command
curl -X GET http://157.90.81.209:3080/api/convos/gen_title/CONVO_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Retrieves an AI-generated title (if ready) for a conversation. Some clients poll this shortly after conversation creation.

2️⃣ Conversation Sharing
Category

Sharing

Endpoint

POST /api/share/{conversationId} (create share link)

curl command
curl -X POST http://157.90.81.209:3080/api/share/CONVO_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Creates a shareable link for the given conversation and returns share metadata (shareId / url).

Category

Sharing

Endpoint

GET /api/share (list share links)

curl command
curl -X GET "http://157.90.81.209:3080/api/share?pageSize=25&isPublic=true&sortBy=createdAt&sortDirection=desc&search=project" \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Lists share links created by the authenticated user. Supports paging/filtering (pageSize, isPublic, sorting, search, cursor).

Category

Sharing

Endpoint

GET /api/share/{shareId} (retrieve shared convo — typically public)

curl command
curl -X GET http://157.90.81.209:3080/api/share/SHARE_ID_HERE

Explanation

Fetches the shared conversation content by shareId. Often does not require auth (depends on whether share is public).

Category

Sharing

Endpoint

GET /api/share/link/{conversationId} (share info by convo)

curl command
curl -X GET http://157.90.81.209:3080/api/share/link/CONVO_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Checks whether a conversation already has a share link and returns share metadata if it exists.

Category

Sharing

Endpoint

PATCH /api/share/{shareId} (update share settings)

curl command
curl -X PATCH http://157.90.81.209:3080/api/share/SHARE_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "isPublic": false,
    "title": "Shared Conversation Title (Optional)"
  }'

Explanation

Updates share link settings (commonly toggling public/private, sometimes title/metadata depending on version).

Category

Sharing

Endpoint

DELETE /api/share/{shareId} (revoke share)

curl command
curl -X DELETE http://157.90.81.209:3080/api/share/SHARE_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Revokes (deletes) the share link so the conversation is no longer accessible via that shared URL.
