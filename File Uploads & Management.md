

**Base URL**

```
http://157.90.81.209:3080
```

Conventions:

* `JWT_TOKEN_HERE` → valid access token
* `SESSION_ID_HERE` → conversationId / sessionId
* `FILE_ID_HERE` → uploaded file ID
* All upload/delete endpoints **require authentication**

---

## 1️⃣ File Uploads & Management

---

### Category

Files

### Endpoint

**POST /api/files** (upload file)

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/files \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -F "file=@/path/to/document.pdf"
```

### Explanation

Uploads a file (PDF, text, image, etc.) for use in chat context, agents, or RAG.
Returns file metadata including a `fileId`.

---

### Category

Files

### Endpoint

**POST /api/files** (upload multiple files)

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/files \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -F "files[]=@/path/to/file1.pdf" \
  -F "files[]=@/path/to/file2.txt"
```

### Explanation

Uploads multiple files in a single request. The response may contain an array of uploaded file metadata.

---

### Category

Files

### Endpoint

**GET /api/files/{sessionId}** (list files)

### curl command

```bash
curl -X GET "http://157.90.81.209:3080/api/files/SESSION_ID_HERE?detail=full" \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Lists all files associated with a session/conversation.
Use `detail=simple` for minimal metadata.

---

### Category

Files

### Endpoint

**GET /api/files/{sessionId}/{fileId}** (download)

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/files/SESSION_ID_HERE/FILE_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -o downloaded_file.bin
```

### Explanation

Downloads an uploaded file as binary data (original MIME type preserved).

---

### Category

Files

### Endpoint

**DELETE /api/files/{sessionId}/{fileId}**

### curl command

```bash
curl -X DELETE http://157.90.81.209:3080/api/files/SESSION_ID_HERE/FILE_ID_HERE \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Deletes a previously uploaded file and removes it from the associated context.

---

### Category

Files

### Endpoint

**POST /api/upload** (alias)

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/upload \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -F "file=@/path/to/image.png"
```

### Explanation

Alternate upload endpoint behaving the same as `/api/files`. Present in some deployments for compatibility.

---

## 2️⃣ Speech Recognition (STT)

---

### Category

Speech – STT

### Endpoint

**POST /api/files/speech/stt**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/files/speech/stt \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -F "file=@/path/to/audio.wav"
```

### Explanation

Uploads an audio file and returns its speech transcription as text.

---

## 3️⃣ Text-to-Speech (TTS)

---

### Category

Speech – TTS

### Endpoint

**POST /api/files/speech/tts**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/files/speech/tts \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello! This is a text-to-speech test.",
    "voice": "default",
    "language": "en"
  }'
```

### Explanation

Converts text into spoken audio.
Response may be binary audio data or a JSON object with a downloadable URL.

---

### Category

Speech – TTS

### Endpoint

**GET /api/files/speech/tts/voices**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/files/speech/tts/voices \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Returns the list of available TTS voices, languages, and voice IDs.

---

### Category

Speech – TTS

### Endpoint

**POST /api/files/speech/tts/manual**

### curl command

```bash
curl -X POST http://157.90.81.209:3080/api/files/speech/tts/manual \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "This audio will be generated and stored for manual download.",
    "voice": "default"
  }'
```

### Explanation

Generates a speech audio file and returns a reference or link for manual download.

---

### Category

Speech

### Endpoint

**GET /api/files/speech/config/get**

### curl command

```bash
curl -X GET http://157.90.81.209:3080/api/files/speech/config/get \
  -H "Authorization: Bearer JWT_TOKEN_HERE"
```

### Explanation

Returns configuration details for speech services (enabled providers, supported languages, etc.).

---

## 4️⃣ Common Errors & Notes

* **400 Bad Request**

  * Unsupported file type
  * Invalid speech payload
* **401 Unauthorized**

  * Missing or invalid JWT
* **413 Payload Too Large**

  * File exceeds size limit
* **404 Not Found**

  * File or session does not exist
* **Speech features**

  * Require STT/TTS provider keys (e.g. OpenAI Whisper, ElevenLabs)

---
