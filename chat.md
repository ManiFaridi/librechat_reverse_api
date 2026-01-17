# login
```bash
curl 'http://157.90.81.209:3080/api/auth/login' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer undefined' \
  -H 'Connection: keep-alive' \
  -H 'Content-Type: application/json' \
  -H 'DNT: 1' \
  -H 'Origin: http://157.90.81.209:3080' \
  -H 'Referer: http://157.90.81.209:3080/login' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --data-raw '{"email":"manifaridi03@gmail.com","password":"swN8RFQKN2JUsrk"}' \
  --insecure
```

# get active jobs
```bash
curl 'http://157.90.81.209:3080/api/agents/chat/active' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDY1ODMsImV4cCI6MTc2ODY0NzQ4M30.TfYfwzrEl0wZUK-kW6J1t7Sxa6GqEnamPeq9O0bHwKg' \
  -H 'Connection: keep-alive' \
  -H 'DNT: 1' \
  -H 'If-None-Match: W/"13-aCBUftppJUMG5GA7lAVj14M3EMw"' \
  -H 'Referer: http://157.90.81.209:3080/c/new' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --insecure
```

# sending new message (new convo)
```bash
curl 'http://157.90.81.209:3080/api/agents/chat/openAI'   -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDQ2NzYsImV4cCI6MTc2ODY0NTU3Nn0.fOljsSlf5751CUo3hAU8z80lz2skT5h6DZ_3SJ9mxtg'   -H 'Referer: http://157.90.81.209:3080/c/new'   -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36'   -H 'Accept: application/json, text/plain, */*'   -H 'DNT: 1'   -H 'Content-Type: application/json'   --data-raw '{"text":"hello","sender":"User","clientTimestamp":"2026-01-17T11:11:26","isCreatedByUser":true,"parentMessageId":"00000000-0000-0000-0000-000000000000","messageId":"cf578a27-4f78-4b90-9a4f-6be821e0215d","error":false,"endpoint":"openAI","model":"gpt-5.2","spec":"gpt-5.2-default","key":"never","isTemporary":false,"isRegenerate":false,"isContinued":false,"ephemeralAgent":{"mcp":[],"web_search":false,"file_search":false,"execute_code":false,"artifacts":false}}'   --insecure
```

# generate a title for the convo
```bash
curl 'http://157.90.81.209:3080/api/convos/gen_title/e0305834-ee0e-4345-9ab4-73d502dc9a97' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDU3ODAsImV4cCI6MTc2ODY0NjY4MH0.8D8gx5iBXFHXoGOXed3b8ZuCERskZVsHfzaE45o4xOs' \
  -H 'Connection: keep-alive' \
  -H 'DNT: 1' \
  -H 'Referer: http://157.90.81.209:3080/c/e0305834-ee0e-4345-9ab4-73d502dc9a97' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --insecure
```

# reading the convo
```bash
curl 'http://157.90.81.209:3080/api/messages/7bed9d34-7601-4ec2-a0ad-ce785dd6200a' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDQ3MzcsImV4cCI6MTc2ODY0NTYzN30.E_Lgtsf4295wxOqyJNsavna-AFx35EsfgpNk4X-U-08' \
  -H 'Connection: keep-alive' \
  -H 'DNT: 1' \
  -H 'Referer: http://157.90.81.209:3080/c/7bed9d34-7601-4ec2-a0ad-ce785dd6200a' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --insecure
```

# sending a message in an existing convo
```bash
curl 'http://157.90.81.209:3080/api/agents/chat/openAI' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDQ3MzcsImV4cCI6MTc2ODY0NTYzN30.E_Lgtsf4295wxOqyJNsavna-AFx35EsfgpNk4X-U-08' \
  -H 'Connection: keep-alive' \
  -H 'Content-Type: application/json' \
  -H 'DNT: 1' \
  -H 'Origin: http://157.90.81.209:3080' \
  -H 'Referer: http://157.90.81.209:3080/c/7bed9d34-7601-4ec2-a0ad-ce785dd6200a' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --data-raw '{"text":"meow meow","sender":"User","clientTimestamp":"2026-01-17T11:21:05","isCreatedByUser":true,"parentMessageId":"5064181a-31b6-4c9c-85f5-ccd0e651e7e1","conversationId":"7bed9d34-7601-4ec2-a0ad-ce785dd6200a","messageId":"4ef9e632-ea4a-43bb-a188-4a5da3ad7fd5","error":false,"endpoint":"openAI","model":"gpt-5.2","resendFiles":true,"spec":"gpt-5.2-default","key":"never","isTemporary":false,"isRegenerate":false,"isContinued":false,"ephemeralAgent":{"mcp":[],"web_search":false,"file_search":false,"execute_code":false,"artifacts":false}}' \
  --insecure
```

# get stream content
```bash
curl 'http://157.90.81.209:3080/api/agents/chat/stream/7bed9d34-7601-4ec2-a0ad-ce785dd6200a' \
  -H 'Accept: */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDQ3MzcsImV4cCI6MTc2ODY0NTYzN30.E_Lgtsf4295wxOqyJNsavna-AFx35EsfgpNk4X-U-08' \
  -H 'Connection: keep-alive' \
  -H 'DNT: 1' \
  -H 'Referer: http://157.90.81.209:3080/c/7bed9d34-7601-4ec2-a0ad-ce785dd6200a' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --insecure
```

# stopping request (halt)
```bash
curl 'http://157.90.81.209:3080/api/agents/chat/abort' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDQ3MzcsImV4cCI6MTc2ODY0NTYzN30.E_Lgtsf4295wxOqyJNsavna-AFx35EsfgpNk4X-U-08' \
  -H 'Connection: keep-alive' \
  -H 'Content-Type: application/json' \
  -H 'DNT: 1' \
  -H 'Origin: http://157.90.81.209:3080' \
  -H 'Referer: http://157.90.81.209:3080/c/7bed9d34-7601-4ec2-a0ad-ce785dd6200a' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --data-raw '{"conversationId":"7bed9d34-7601-4ec2-a0ad-ce785dd6200a"}' \
  --insecure
```

# mcp reinitialize
```bash
curl 'http://157.90.81.209:3080/api/mcp/neva-mcp/reinitialize' \
  -X 'POST' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDU3ODAsImV4cCI6MTc2ODY0NjY4MH0.8D8gx5iBXFHXoGOXed3b8ZuCERskZVsHfzaE45o4xOs' \
  -H 'Connection: keep-alive' \
  -H 'Content-Length: 0' \
  -H 'DNT: 1' \
  -H 'Origin: http://157.90.81.209:3080' \
  -H 'Referer: http://157.90.81.209:3080/c/new' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --insecure
```

# mcp servers + tools list
```bash
curl 'http://157.90.81.209:3080/api/mcp/tools' \
  -H 'Accept: application/json, text/plain, */*' \
  -H 'Accept-Language: en-US,en;q=0.9,de-DE;q=0.8,de;q=0.7' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Njc5YWEwYzUwNDAyNGM0ZjBiZjc4NCIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlmYXJpZGkwM0BnbWFpbC5jb20iLCJpYXQiOjE3Njg2NDU3ODAsImV4cCI6MTc2ODY0NjY4MH0.8D8gx5iBXFHXoGOXed3b8ZuCERskZVsHfzaE45o4xOs' \
  -H 'Connection: keep-alive' \
  -H 'DNT: 1' \
  -H 'If-None-Match: W/"78a9-/y5om+6hlwtUT8kn6CgoiYXq8B8"' \
  -H 'Referer: http://157.90.81.209:3080/c/new' \
  -H 'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' \
  --insecure
```
