# Nexa — Personal AI Voice Assistant

Nexa is a local AI-powered, voice-controlled personal assistant for Windows. It combines AI conversations, speech recognition, multilingual responses, text-to-speech, wake-word activation, and desktop automation in a modern React-based interface with a Python FastAPI backend.

Nexa uses the Qwen3 language model through Ollama for local AI inference, allowing users to interact with their computer using natural voice and text commands.

---

## Features

### 1. Voice Interaction
- Interact with Nexa using your microphone.
- Speech recognition for English and Kannada.
- English and Kannada AI responses.
- English and Kannada text-to-speech support.
- Voice-based interaction with the assistant.

### 2. Wake-Word Activation
- Activate the assistant using the wake phrase **"Hey Nexa"**.
- English wake-word detection.
- Hands-free assistant activation.

### 3. AI-Powered Conversations
- Local AI inference using Qwen3 through Ollama.
- AI-powered natural language conversations.
- Local processing of AI conversations through the configured Ollama model.
- Chat history with saved conversations.
- Reopen and delete saved conversations.
- Support for English and Kannada conversations.

### 4. Desktop Automation

Open supported Windows applications and locations:

- Google Chrome
- Visual Studio Code
- Calculator
- Downloads
- Windows Settings
- Task Manager

Additional supported desktop commands include:

- Volume control.
- Brightness control.
- Battery status.
- Screenshot capture.
- Computer lock.

### 5. Desktop Tools

**System Monitor**
- View CPU usage.
- Monitor RAM usage.
- Check disk information.
- View battery information.
- Display operating system information.

**File Search**
- Search for files on the computer.
- Find files using search terms.
- Open supported search results.

**Reminders**
- Create reminders.
- View reminders.
- Complete reminders.
- Undo completed reminders.
- Refresh reminder information.
- Delete reminders.

**Chat History**
- Save previous conversations.
- View saved conversations.
- Reopen previous conversations.
- Delete saved conversations.

### 6. Web Search
- Search Google directly from Nexa.
- Search YouTube directly from Nexa.
- Recognize natural-language search commands.
- Open search results in the default browser.

Examples:

```text
python tutorials in google
search Python programming on Google
search machine learning in Google
```

YouTube examples:

```text
python tutorials in youtube
search Java tutorials on YouTube
search machine learning videos on YouTube
```

Wake-word search example:

```text
Hey Nexa, search Python tutorials in Google
```

### 7. User Interface
- Modern dark-themed interface.
- React-based dashboard.
- Sidebar navigation.
- AI conversation interface.
- Voice interface.
- System Monitor dashboard.
- Reminders management.
- Chat History.
- File Search.
- Settings.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, JavaScript |
| Backend | Python, FastAPI |
| AI Model | Qwen3 via Ollama |
| Speech Recognition | Browser Speech Recognition API |
| English Text-to-Speech | Web Speech API |
| Kannada Text-to-Speech | Sarvam AI |
| System Monitoring | psutil |
| API Communication | HTTP / REST API |
| Styling | CSS |
| Development Environment | Visual Studio Code |

---

## System Requirements

- Windows 10 or Windows 11.
- Node.js and npm.
- Python 3.11.
- Ollama.
- Qwen3 model used by the project.
- Sarvam AI API key for Kannada text-to-speech.
- Microphone for voice interaction.
- Internet connection for web searches and optional cloud-based services.

---

## Installation and Setup

### 1. Clone or Download the Project

Clone the repository:

```bash
git clone https://github.com/parrtha/-Nexa-Personal-AI-Assistant.git
```

Navigate to the project directory:

```bash
cd -Nexa-Personal-AI-Assistant
```

Alternatively, download the repository and open its folder in Visual Studio Code.

### 2. Install Frontend Dependencies

From the project root:

```bash
npm install
```

### 3. Configure Backend Dependencies

Open a terminal in the `backend` directory:

```bash
cd backend
```

If `requirements.txt` exists:

```bash
py -3.11 -m pip install -r requirements.txt
```

If your project uses a different dependency filename, use that filename instead.

### 4. Configure Environment Variables

Create or update the backend `.env` file.

For Kannada text-to-speech, configure:

```env
SARVAM_API_KEY=your_sarvam_api_key
OLLAMA_MODEL=qwen3:1.7b
```

**Important:**
- Keep API keys private.
- Never commit `.env` files to a public repository.
- Sarvam AI is optional for Kannada TTS.
- Ollama is used for local AI inference.

### 5. Install and Configure Ollama

Download Ollama:

https://ollama.com/download

Check the installation:

```bash
ollama --version
```

Download the Qwen3 model:

```bash
ollama pull qwen3:1.7b
```

Verify the installed model:

```bash
ollama list
```

Test the model:

```bash
ollama run qwen3:1.7b
```

### 6. Start the Backend

Open a terminal in the `backend` directory:

```bash
py -3.11 -m uvicorn main:app --host 127.0.0.1 --port 8010 --reload
```

Backend address:

```text
http://127.0.0.1:8010
```

FastAPI Swagger documentation:

```text
http://127.0.0.1:8010/docs
```

### 7. Start the Frontend

Open another terminal in the project root:

```bash
npm run dev
```

Open the Vite development URL:

```text
http://localhost:5173
```

If Vite selects another port, use the URL displayed in the terminal.

---

## Running Nexa

Nexa requires three services:

1. **Ollama:** Runs the local AI model.
2. **FastAPI:** Handles backend processing and desktop commands.
3. **React + Vite:** Provides the user interface.

Start Ollama, then start the backend and frontend in separate terminals.

Once all services are running, open Nexa in your browser and begin interacting with the assistant.

---

## Example Commands

### AI Conversation

```text
Hello Nexa
How are you?
Explain artificial intelligence.
What is Python?
```

### Application Commands

```text
Open Chrome
Open Calculator
Open Notepad
Open Visual Studio Code
Open Settings
Open Task Manager
```

### Folder Commands

```text
Open Downloads
Open Desktop
Open Documents
```

### Google Search

```text
python tutorials in google
search Python programming on Google
search machine learning in Google
```

### YouTube Search

```text
python tutorials in youtube
search Java tutorials on YouTube
search machine learning videos on YouTube
```

### System Commands

```text
Increase volume
Decrease volume
Mute volume
Increase brightness
Decrease brightness
Check battery status
Take screenshot
Lock computer
```

### Kannada Commands

```text
ಕ್ಯಾಲ್ಕುಲೇಟರ್ ತೆರೆಯಿರಿ
ವಾಲ್ಯೂಮ್ ಜಾಸ್ತಿ ಮಾಡು
ಬ್ಯಾಟರಿ ಎಷ್ಟು ಇದೆ?
ಸ್ಕ್ರೀನ್‌ಶಾಟ್ ತೆಗೆ
ಡೌನ್‌ಲೋಡ್ಸ್ ತೆರೆಯಿರಿ
```

---

## API and Backend

The backend is built using FastAPI and provides the communication layer between the frontend, AI model, and desktop features.

Main backend components:

| File | Responsibility |
|---|---|
| `main.py` | Main FastAPI application and chat processing |
| `commands.py` | Windows command execution |
| `desktop_features.py` | Desktop feature API routes |
| `web_search.py` | Web search functionality |

The backend API documentation is available at:

```text
http://127.0.0.1:8010/docs
```

---

## Testing and Project Status

Nexa's main features have been tested locally.

| Feature | Testing Status |
|---|---|
| Frontend and backend | Tested |
| Local AI with Ollama | Tested |
| English voice interaction | Tested |
| Kannada voice interaction | Tested |
| English and Kannada TTS | Tested |
| Hey Nexa wake word | Tested |
| Windows application commands | Tested |
| Google and YouTube search | Tested |
| System Monitor | Tested |
| File Search | Tested |
| Reminders CRUD operations | Tested |
| Chat History and reopening conversations | Tested |

Nexa currently runs locally through its React frontend, FastAPI backend, and Ollama service.

**Note:** Kannada text-to-speech requires a valid Sarvam AI API key. Browser speech features depend on browser support and permissions. The application is designed for local use and is not packaged as a Windows installer.

---

## Troubleshooting

### Ollama Connection Error

Check whether Ollama is running:

```bash
ollama list
```

If the required model is missing:

```bash
ollama pull qwen3:1.7b
```

### Backend Error

Check that Python 3.11 and the backend dependencies are installed.

Start the backend again:

```bash
py -3.11 -m uvicorn main:app --host 127.0.0.1 --port 8010 --reload
```

### Frontend Error

From the project root:

```bash
npm install
npm run dev
```

### Microphone Not Working

- Allow microphone access in your browser.
- Check the selected microphone.
- Reload the Nexa application.
- Verify browser speech recognition support.

### Kannada TTS Not Working

- Check the `SARVAM_API_KEY` in `backend/.env`.
- Verify that the API key is valid.
- Restart the backend after changing environment variables.

### Google or YouTube Search Not Working

- Check the search phrase.
- Confirm that the backend is running.
- Verify the search intent handling in `main.py`.
- Restart the backend after code changes.

---

## Security and Privacy

- Ollama performs local AI inference on the computer.
- The backend is configured to bind to localhost for personal desktop use.
- Desktop automation executes actions on the local Windows computer.
- Sarvam AI is an external service used for optional Kannada text-to-speech.
- Google and YouTube searches require browser access and internet connectivity.
- API keys and secrets should be stored in environment variables.
- Do not expose the backend publicly without appropriate authentication and security controls.

**Privacy note:** Nexa uses local AI, but not every feature is offline. External search and optional cloud speech services require internet connectivity.

---

## Future Improvements

- Improved wake-word detection.
- More natural voice conversations.
- Enhanced multilingual support.
- More Windows automation commands.
- Improved system monitoring.
- Advanced file management.
- Better reminder notifications.
- Improved error handling and reliability.
- Windows desktop installer.

These are possible future enhancements and are not necessarily implemented in the current version.

---

## Author

**Partha R**  
**Lava S V**

**Project:** Nexa — Personal AI Voice Assistant

**Category:** Artificial Intelligence / Desktop Automation

**Platform:** Windows

**GitHub Repository:**  
https://github.com/parrtha/-Nexa-Personal-AI-Assistant

---

## Acknowledgement

Nexa was developed as a personal AI assistant project using React, Python, FastAPI, Ollama, Qwen3, and speech technologies.

<p align="center">

**Nexa — Your Personal AI Assistant**

*Local. Private. Personal.*

</p>