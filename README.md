# librechat_reverse_api


### Chat Abort (useful for new Neva request preemption)
```bash
curl --path-as-is -i -s -k -X $'POST' \
    -H $'Host: localhost:3080' -H $'Content-Length: 57' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY4MTE1NTM4LCJleHAiOjE3NjgxMTY0Mzh9.KIdPCv0KADvkjf91DOYA_zeTSq74As7DE-3h1wfGXUg' -H $'Accept-Language: en-US,en;q=0.9' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'sec-ch-ua-mobile: ?0' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'Accept: application/json, text/plain, */*' -H $'Content-Type: application/json' -H $'Origin: http://localhost:3080' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/c/new?endpoint=openAI&model=gpt-5.1' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjFmYjI5NDQzNTExMTU0ZGJlZGYyYyIsImlhdCI6MTc2ODExNTUzOCwiZXhwIjoxNzY4NjMzNzY4fQ.PDrlGqLf3etUIRtgCTvaQL4Ul_ZWTNDjjFx-ZAH1Dm8' \
    --data-binary $'{\"conversationId\":\"6510a457-9cdb-4d60-adac-5effc8a8b127\"}' \
    $'http://localhost:3080/api/agents/chat/abort'
```


### authentication:
```bash
curl --path-as-is -i -s -k -X $'POST' \
    -H $'Host: localhost:3080' -H $'Content-Length: 0' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'sec-ch-ua-mobile: ?0' -H $'Origin: http://localhost:3080' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjE1OWU2YTY1Y2Y2YWFkNjA3ZmRhMCIsImlhdCI6MTc2Nzk4ODI5OCwiZXhwIjoxNzY4NTkyNDg1fQ.ZZq9Uh-Emd8p9dWwjkUajrlPWtOpXIYolXHfgAx9gQk' \
    $'http://localhost:3080/api/auth/refresh'
```

### authentication - username/password:
```bash
curl --path-as-is -i -s -k -X $'POST' \
    -H $'Host: localhost:3080' -H $'Content-Length: 48' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'Content-Type: application/json' -H $'sec-ch-ua-mobile: ?0' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'Origin: http://localhost:3080' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/login' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjE1OWU2YTY1Y2Y2YWFkNjA3ZmRhMCIsImlhdCI6MTc2Nzk4ODI5OCwiZXhwIjoxNzY4NTkyNDg1fQ.ZZq9Uh-Emd8p9dWwjkUajrlPWtOpXIYolXHfgAx9gQk' \
    --data-binary $'{\"email\":\"mani@mani.mani\",\"password\":\"manimani\"}' \
    $'http://localhost:3080/api/auth/login'
```


### get_chats:
```bash
curl --path-as-is -i -s -k -X $'GET' \
    -H $'Host: localhost:3080' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY4MDI4OTY5LCJleHAiOjE3NjgwMjk4Njl9.5Ei9T2qObwZOdKzRfVp7MAbcOq4RWJF29wOahNi9D0Y' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'sec-ch-ua-mobile: ?0' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/c/70ba2785-5cb5-41f8-a12f-94feabce70a2' -H $'Accept-Encoding: gzip, deflate, br' -H $'If-None-Match: W/\"8a1-PoF2L/duIuiEjc5N76Rl7UBwgO8\"' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjFmYjI5NDQzNTExMTU0ZGJlZGYyYyIsImlhdCI6MTc2ODAyODk2OSwiZXhwIjoxNzY4NjMzNzY5fQ.vGQdpexWjN9NQwAHSKCr3rzgZQZTM00WiauhLVIPlBU' \
    $'http://localhost:3080/api/convos'
```



### prompt:
```bash
curl --path-as-is -i -s -k -X $'POST' \
    -H $'Host: localhost:3080' -H $'Content-Length: 436' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY4MDI4OTY5LCJleHAiOjE3NjgwMjk4Njl9.5Ei9T2qObwZOdKzRfVp7MAbcOq4RWJF29wOahNi9D0Y' -H $'Accept-Language: en-US,en;q=0.9' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'sec-ch-ua-mobile: ?0' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'Accept: application/json, text/plain, */*' -H $'Content-Type: application/json' -H $'Origin: http://localhost:3080' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/c/new' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjFmYjI5NDQzNTExMTU0ZGJlZGYyYyIsImlhdCI6MTc2ODAyODk2OSwiZXhwIjoxNzY4NjMzNzY5fQ.vGQdpexWjN9NQwAHSKCr3rzgZQZTM00WiauhLVIPlBU' \
    --data-binary $'{\"text\":\"hello\",\"sender\":\"User\",\"clientTimestamp\":\"2026-01-10T08:10:09\",\"isCreatedByUser\":true,\"parentMessageId\":\"00000000-0000-0000-0000-000000000000\",\"messageId\":\"a878dd62-29f8-4bd4-9072-53ff6f59b730\",\"error\":false,\"endpoint\":\"openAI\",\"model\":\"gpt-5.1\",\"key\":\"never\",\"isTemporary\":false,\"isRegenerate\":false,\"isContinued\":false,\"ephemeralAgent\":{\"execute_code\":false,\"web_search\":false,\"file_search\":false,\"artifacts\":false,\"mcp\":[]}}' \
    $'http://localhost:3080/api/agents/chat/openAI'
```


### prompt-response-stream:
```bash
curl --path-as-is -i -s -k -X $'GET' \
    -H $'Host: localhost:3080' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY4MDI4OTY5LCJleHAiOjE3NjgwMjk4Njl9.5Ei9T2qObwZOdKzRfVp7MAbcOq4RWJF29wOahNi9D0Y' -H $'Accept-Language: en-US,en;q=0.9' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'sec-ch-ua-mobile: ?0' -H $'Accept: */*' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/c/new' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjFmYjI5NDQzNTExMTU0ZGJlZGYyYyIsImlhdCI6MTc2ODAyODk2OSwiZXhwIjoxNzY4NjMzNzY5fQ.vGQdpexWjN9NQwAHSKCr3rzgZQZTM00WiauhLVIPlBU' \
    $'http://localhost:3080/api/agents/chat/stream/70ba2785-5cb5-41f8-a12f-94feabce70a2'
```

### chat-title-generation-result:
```bash
curl --path-as-is -i -s -k -X $'GET' \
    -H $'Host: localhost:3080' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY4MDI4OTY5LCJleHAiOjE3NjgwMjk4Njl9.5Ei9T2qObwZOdKzRfVp7MAbcOq4RWJF29wOahNi9D0Y' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'sec-ch-ua-mobile: ?0' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/c/70ba2785-5cb5-41f8-a12f-94feabce70a2' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjFmYjI5NDQzNTExMTU0ZGJlZGYyYyIsImlhdCI6MTc2ODAyODk2OSwiZXhwIjoxNzY4NjMzNzY5fQ.vGQdpexWjN9NQwAHSKCr3rzgZQZTM00WiauhLVIPlBU' \
    $'http://localhost:3080/api/convos/gen_title/70ba2785-5cb5-41f8-a12f-94feabce70a2'
```

### chat-messages:
```bash
curl --path-as-is -i -s -k -X $'GET' \
    -H $'Host: localhost:3080' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY4MDI4OTY5LCJleHAiOjE3NjgwMjk4Njl9.5Ei9T2qObwZOdKzRfVp7MAbcOq4RWJF29wOahNi9D0Y' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'sec-ch-ua-mobile: ?0' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/c/70ba2785-5cb5-41f8-a12f-94feabce70a2' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjFmYjI5NDQzNTExMTU0ZGJlZGYyYyIsImlhdCI6MTc2ODAyODk2OSwiZXhwIjoxNzY4NjMzNzY5fQ.vGQdpexWjN9NQwAHSKCr3rzgZQZTM00WiauhLVIPlBU' \
    $'http://localhost:3080/api/messages/70ba2785-5cb5-41f8-a12f-94feabce70a2'
```



prompt api:
url: `/api/agents/chat/openAI/`
req_body:
```
POST /api/agents/chat/openAI HTTP/1.1
Host: localhost:3080
Content-Length: 436
sec-ch-ua-platform: "Linux"
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInVzZXJuYW1lIjoibWFuaSIsInByb3ZpZGVyIjoibG9jYWwiLCJlbWFpbCI6Im1hbmlAbWFuaS5tYW5pIiwiaWF0IjoxNzY3OTg3Njg2LCJleHAiOjE3Njc5ODg1ODZ9.0hEvO3wRhLxekxHd2Ykvd305nIYp6o6drbAgeeVC0r4
Accept-Language: en-US,en;q=0.9
sec-ch-ua: "Chromium";v="143", "Not A(Brand";v="24"
sec-ch-ua-mobile: ?0
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
Accept: application/json, text/plain, */*
Content-Type: application/json
Origin: http://localhost:3080
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: http://localhost:3080/c/new
Accept-Encoding: gzip, deflate, br
Cookie: refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjE1OWU2YTY1Y2Y2YWFkNjA3ZmRhMCIsImlhdCI6MTc2Nzk4NzY4NiwiZXhwIjoxNzY4NTkyNDg2fQ._5P-OtGkK_J0fN3ZMjtVzMAj0YrifodMitB72l3bstk; token_provider=librechat
Connection: keep-alive

{"text":"hello","sender":"User","clientTimestamp":"2026-01-09T20:44:27","isCreatedByUser":true,"parentMessageId":"00000000-0000-0000-0000-000000000000","messageId":"40e8120a-e3a0-4f08-a7dd-898ae1d5296d","error":false,"endpoint":"openAI","model":"gpt-5.1","key":"never","isTemporary":false,"isRegenerate":false,"isContinued":false,"ephemeralAgent":{"execute_code":false,"web_search":false,"file_search":false,"artifacts":false,"mcp":[]}}
```


