# librechat_reverse_api


authentication:

curl --path-as-is -i -s -k -X $'POST' \
    -H $'Host: localhost:3080' -H $'Content-Length: 0' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'sec-ch-ua-mobile: ?0' -H $'Origin: http://localhost:3080' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjE1OWU2YTY1Y2Y2YWFkNjA3ZmRhMCIsImlhdCI6MTc2Nzk4ODI5OCwiZXhwIjoxNzY4NTkyNDg1fQ.ZZq9Uh-Emd8p9dWwjkUajrlPWtOpXIYolXHfgAx9gQk' \
    $'http://localhost:3080/api/auth/refresh'

authentication - username/password:
curl --path-as-is -i -s -k -X $'POST' \
    -H $'Host: localhost:3080' -H $'Content-Length: 48' -H $'sec-ch-ua-platform: \"Linux\"' -H $'Accept-Language: en-US,en;q=0.9' -H $'Accept: application/json, text/plain, */*' -H $'sec-ch-ua: \"Chromium\";v=\"143\", \"Not A(Brand\";v=\"24\"' -H $'Content-Type: application/json' -H $'sec-ch-ua-mobile: ?0' -H $'User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36' -H $'Origin: http://localhost:3080' -H $'Sec-Fetch-Site: same-origin' -H $'Sec-Fetch-Mode: cors' -H $'Sec-Fetch-Dest: empty' -H $'Referer: http://localhost:3080/login' -H $'Accept-Encoding: gzip, deflate, br' -H $'Connection: keep-alive' \
    -b $'token_provider=librechat; refreshToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5NjEzZGIzNTliOTdiN2FjNjA0MmQwMiIsInNlc3Npb25JZCI6IjY5NjE1OWU2YTY1Y2Y2YWFkNjA3ZmRhMCIsImlhdCI6MTc2Nzk4ODI5OCwiZXhwIjoxNzY4NTkyNDg1fQ.ZZq9Uh-Emd8p9dWwjkUajrlPWtOpXIYolXHfgAx9gQk' \
    --data-binary $'{\"email\":\"mani@mani.mani\",\"password\":\"manimani\"}' \
    $'http://localhost:3080/api/auth/login'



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


