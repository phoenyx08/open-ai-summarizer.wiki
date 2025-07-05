# PDF Summarization API Service

## ✅ Objective
Build a backend service that:
1. Accepts PDF documents via a secure API endpoint.
2. Extracts and summarizes their contents in English using the OpenAI API.
3. Forwards the generated summary to another secure API endpoint.

---

## 🔧 Technical Requirements

### 1. Tech Stack
- **Backend Framework**: Python 3.9+ with FastAPI
- **PDF Processing**: PyMuPDF (`fitz`)
- **OpenAI Integration**: `openai` Python package
- **HTTP Requests**: `requests`
- **API Security**: Bearer token authentication
- **Environment Configuration**: `os.environ` (or `python-dotenv`)

---

### 2. API Specification

#### POST `/upload`

**Request**

- **Headers**:
  - `Authorization: Bearer <INBOUND_API_TOKEN>`
- **Body (multipart/form-data)**:
  - `file`: PDF document

**Response**

- `200 OK`: `{ "status": "summary sent successfully" }`
- `403 Forbidden`: If API token is missing or invalid
- `500 Internal Server Error`: On processing failure

---

### 3. PDF Handling
- Extract full text from each page using PyMuPDF.
- If the PDF has no extractable text, return a `500` error.

---

### 4. Summarization Logic
- Send extracted text to OpenAI API (`gpt-4` or `gpt-4o`).
- Use the prompt:  
  > “Summarize the following document in English, regardless of the language it's written in: [TEXT]”
- Limit token usage to prevent excessive costs (e.g., truncate or summarize in chunks if text is long).

---

### 5. Destination Summary Posting
- Send the resulting summary to a configured destination API.
- Use `POST` with JSON body:
  ```json
  {
    "summary": "The summarized content..."
  }
  ```
- Include `Authorization: Bearer <DEST_API_TOKEN>` in headers.
- Fail gracefully and log any HTTP errors (e.g., 4xx, 5xx responses).

---

### 6. Configuration (via Environment Variables)
- `INBOUND_API_TOKEN`
- `DEST_API_URL`
- `DEST_API_TOKEN`
- `OPENAI_API_KEY`

(Optionally use `.env` file with a loader like `python-dotenv`).

---

### 7. Logging & Error Handling
- Log all errors with meaningful messages.
- Validate PDF and catch edge cases (e.g., encrypted or blank files).
- Raise HTTPException with appropriate codes.

---

### 8. Bonus / Optional Features
- Dockerize the service for easy deployment.
- Rate limiting / usage logging.
- Unit tests for each core function.

---

## 📁 Deliverables
- Python project (e.g., `main.py` or `app/`)
- `requirements.txt` or `pyproject.toml`
- `.env.example` file
- README with setup instructions
- (Optional) `Dockerfile`
