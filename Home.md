# AI Chat Application

## Overview
This FastAPI application serves as a backend for a chat interface that interacts with the **Ollama API**. It provides a homepage and a `/chat` endpoint to send user messages to the Ollama API and retrieve AI-generated responses.

---

## Features
1. **Homepage**: Renders an HTML template (`index.html`) for the frontend.
2. **Chat Endpoint**: Accepts user messages via a POST request, sends them to the Ollama API, and returns the AI's response.
3. **Logging**: Logs important events (e.g., API requests, errors) to both a file (`app.log`) and the console.
4. **Static Files**: Serves static files (CSS, JS, etc.) from the `static` directory.
5. **Templates**: Uses Jinja2 templates for rendering HTML.

---

>[!Important] 
> An AI Chat application utilizing Ollama as its backend requires a running Ollama server instance. This server must be active and listening on port 11434 for the chatbot to function correctly. The application relies on this connection to access and utilize the language models provided by Ollama.
 
use following command to run ollama server

```pwsh
ollama serve
```
---

## Code Structure

### Imports
```python
from fastapi import FastAPI, Request, Body
from fastapi.responses import HTMLResponse, JSONResponse
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates
import requests
import logging
import pathlib
import os
```
- **FastAPI**: Core framework for building the API.
- **Request**: Handles incoming HTTP requests.
- **Body**: Parses JSON data from the request body.
- **HTMLResponse**: Returns HTML content.
- **JSONResponse**: Returns JSON data.
- **StaticFiles**: Serves static files (CSS, JS, etc.).
- **Jinja2Templates**: Renders HTML templates.
- **requests**: Sends HTTP requests to the Ollama API.
- **logging**: Logs application events.
- **pathlib**: Handles file paths.
- **os**: Interacts with the operating system (not directly used in this code).

---

### Directory Setup
```python
Home = pathlib.Path(__name__).parent / "app"  # Get the path to the app directory
```
- Defines the root directory for the application (`app/`).

---

### Logging Configuration
```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    handlers=[
        logging.FileHandler(Home.parent / "app.log"),
        logging.StreamHandler(),
    ],
)
logger = logging.getLogger(__name__)
```
- Logs are written to both a file (`app.log`) and the console.
- Log format: `Timestamp - Logger Name - Log Level - Message`.
- Log level: `INFO` (can be changed to `DEBUG`, `WARNING`, `ERROR`, or `CRITICAL`).

---

### FastAPI Application
```python
app = FastAPI()
```
- Initializes the FastAPI application.

---

### Static Files
```python
app.mount("/static", StaticFiles(directory=Home/"static"), name="static")
```
- Serves static files (CSS, JS, etc.) from the `app/static` directory.
- Accessible at `/static/`.

---

### Jinja2 Templates
```python
templates = Jinja2Templates(directory=Home/"templates")
```
- Loads HTML templates from the `app/templates` directory.

---

### Homepage Endpoint
```python
@app.get("/", response_class=HTMLResponse)
async def home(request: Request):
    logger.info("Rendering homepage")
    return templates.TemplateResponse("index.html", {"request": request})
```
- **Route**: `/`
- **Method**: `GET`
- **Response**: Renders the `index.html` template.
- **Logs**: Logs when the homepage is accessed.

---

### Chat Endpoint
```python
@app.post("/chat")
async def chat(message: dict = Body(...)):
    logger.info("Received a new chat request")
    user_input = message.get("message")
    if not user_input:
        logger.warning("No message provided in the request")
        return JSONResponse({"error": "Message is required"}, status_code=400)

    logger.info(f"User input: {user_input}")

    try:
        logger.info("Calling Ollama API...")
        response = requests.post(
            "http://localhost:11434/api/chat",
            json={
                "model": "qwen2.5:0.5b",
                "messages": [{"role": "user", "content": user_input}],
                "stream": False,
            },
        )
        response.raise_for_status()

        logger.info(f"Ollama API response: {response.text}")
        ai_response = response.json().get("message", "AI: Sorry, I couldn't process that.")
        logger.info(f"AI response: {ai_response}")
        return {"message": ai_response}
    except requests.exceptions.RequestException as e:
        logger.error(f"Ollama API request failed: {e}")
        return JSONResponse({"error": "Failed to process the request"}, status_code=500)
```
- **Route**: `/chat`
- **Method**: `POST`
- **Request Body**: JSON with a `message` field.
- **Response**: JSON with the AI's response or an error message.
- **Logs**: Logs user input, API calls, and errors.

---

## Directory Structure
```
project/
├── app/
│   ├── main.py          # FastAPI application
│   ├── static/          # Static files (CSS, JS)
│   └── templates/       # HTML templates
│       └── index.html   # Frontend HTML
├── app.log              # Log file
└── requirements.txt     # Python dependencies
```

---

## Running the Application
1. Install dependencies:
   ```bash
   pip install fastapi uvicorn requests
   ```
2. Start the server:
   ```bash
   uvicorn app.main:app --reload
   ```
3. Access the application:
   - Homepage: `http://127.0.0.1:8000/`
   - Chat Endpoint: `http://127.0.0.1:8000/chat`

---

## Example Requests

### Homepage
- **URL**: `http://127.0.0.1:8000/`
- **Method**: `GET`
- **Response**: Renders `index.html`.

### Chat Endpoint
- **URL**: `http://127.0.0.1:8000/chat`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
      "message": "Write a haiku"
  }
  ```
- **Response**:
  ```json
  {
      "message": "Rain drops falling,\nSilent rain, heavy and deep,\nMist dances on the breeze."
  }
  ```

---

## Error Handling
- **Missing Message**: Returns a `400 Bad Request` error if the `message` field is missing.
- **API Failure**: Returns a `500 Internal Server Error` if the Ollama API request fails.

---

## Logs
- Logs are stored in `app.log` and printed to the console.
- Example log entry:
  ```
  2025-02-24 10:15:10,810 - app.main - INFO - Received a new chat request
  2025-02-24 10:15:10,810 - app.main - INFO - User input: Write a haiku
  2025-02-24 10:15:10,812 - app.main - INFO - Calling Ollama API...
  2025-02-24 10:15:16,913 - app.main - INFO - Ollama API response: {"message": "Rain drops falling..."}
  2025-02-24 10:15:16,915 - app.main - INFO - AI response: Rain drops falling...
  ```

---

## Dependencies
- **FastAPI**: Web framework.
- **Uvicorn**: ASGI server to run the application.
- **requests**: HTTP client for interacting with the Ollama API.
- **Jinja2**: Templating engine for HTML.

---

## Future Improvements
1. **Frontend**: Enhance the frontend with JavaScript for a better user experience.
2. **Environment Variables**: Use environment variables for sensitive data (e.g., API URLs).
3. **Testing**: Add unit and integration tests.
4. **Rate Limiting**: Implement rate limiting to prevent abuse.