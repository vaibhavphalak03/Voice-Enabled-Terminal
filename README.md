# 🧠 Voice-Enabled Terminal Emulator  
### An Intelligent & Interactive Python Terminal with Voice Recognition, NLP, and AI Integration  

> **Developer:** [Vaibhav Phalak](https://github.com/vaibhavphalak)  
> **Tech Stack:** Python, Tkinter, SpeechRecognition, pyttsx3, Wikipedia, OpenAI API  

---

## 🚀 Overview  

The **Voice-Enabled Terminal Emulator** is an advanced command-line interface that combines **voice commands**, **natural language understanding**, and **AI assistance**.  
It allows users to execute system commands, search the web, open applications, and interact conversationally — all through voice or text input.  

This project bridges the gap between **traditional terminals** and **AI-powered assistants** using Python.  

---

## ✨ Key Features  

- 🎙️ **Voice Recognition:** Execute commands through speech using the `SpeechRecognition` library.  
- 💬 **Conversational Assistant:** Get smart responses using integrated NLP and OpenAI API.  
- 🌐 **Web Search & Wikipedia:** Ask general questions and fetch summarized information instantly.  
- 📂 **File & Media Control:** Open files, play media, and manage directories directly from the terminal.  
- 🧠 **Context Awareness:** Understands user intent and provides clarification for ambiguous commands.  
- 🔊 **Voice Feedback:** Real-time text-to-speech feedback using `pyttsx3`.  
- 🧩 **Modular Code Structure:** Separated logic for command execution, file operations, and NLP processing.  
- 🪶 **Tkinter UI:** Clean and interactive GUI with output sections for readability.  

---

## 🏗️ Project Structure  

voice_terminal/
│
├── main.py # Entry point (Tkinter UI + Core logic)
├── voice_handler.py # Handles speech recognition and TTS
├── command_executor.py # Executes terminal/system commands
├── nlp_module.py # NLP & OpenAI API integration
├── file_operations.py # File and media management
├── templates/ # Contains UI templates
└── requirements.txt # Required dependencies


---

## ⚙️ Installation  

1. **Clone the repository:**
   ```bash
   git clone https://github.com/vaibhavphalak/voice-enabled-terminal.git
   cd voice-enabled-terminal

🧠 Example Commands
Command Type	Example Input	Description
System	Open Chrome	Launches Chrome browser
Voice	“What’s the time now?”	Responds with the current time
Wikipedia	“Tell me about Python programming”	Summarizes from Wikipedia
File	“Open downloads folder”	Opens the directory
AI Query	“Explain Naive Bayes in simple words”	Responds using OpenAI API
🌟 Future Enhancements

🧬 Add LLM context memory for multi-turn conversations

🔐 Include authentication-based access for system-level tasks

📊 Add analytics dashboard for command usage stats

🧩 Integrate ChatGPT API for deeper conversational intelligence

🧑‍💻 Author

Vaibhav Phalak
🎓 B.Tech in Artificial Intelligence – G.H. Raisoni College of Engineering and Management
📫 Email: vaibhavphalak03@gmail.com

🔗 LinkedIn
 | GitHub

📜 License

This project is licensed under the MIT License – feel free to use, modify, and enhance it.

