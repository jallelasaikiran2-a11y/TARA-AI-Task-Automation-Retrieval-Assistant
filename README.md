# 🚀 TARA AI – Task Automation & Retrieval Assistant

## 🧠 Overview
TARA AI is a desktop-based AI execution agent that understands natural language commands and performs real-world task automation across multiple platforms such as food delivery, transportation, and online services.

The system integrates Large Language Models (LLMs) with browser automation to interpret user intent and execute tasks directly on applications like Swiggy, Zomato, Uber, and Rapido.

---

## 🎯 Problem Statement
Users frequently switch between multiple applications to:

- search for food  
- compare prices  
- book rides  
- perform routine tasks  

This leads to:

- repetitive manual effort  
- decision fatigue  
- inefficient workflows  

---

## 💡 Solution
TARA AI acts as an intelligent middleware that:

- accepts natural language commands  
- executes actions across multiple platforms  
- retrieves and compares results  
- assists users in making faster decisions  

---

## ⚙️ Features (Current)

- 🧠 Natural language command processing using LLM (Groq – LLaMA 3)  
- 🌐 Browser automation using Playwright  
- 🔎 Multi-platform search (Swiggy, Zomato, Uber, Rapido)  
- 📊 Basic result extraction and display  
- 🔗 Redirection to original platforms  

---

## 🚀 Planned Features

- 📊 Cross-platform comparison engine  
- 🧠 Context-aware recommendations  
- ⏰ Smart reminders and scheduling  
- 🗓️ Daily planning assistant  
- 💾 User preference memory  

---

## 🏗️ System Architecture


User Input
↓
FastAPI Backend
↓
LLM (Groq API)
↓
Task Planner
↓
Playwright Automation
↓
Browser (Real-world apps)
↓
Extracted Results → User Interface


---

## 🛠️ Tech Stack

- **Backend:** FastAPI  
- **AI/LLM:** Groq API (LLaMA 3), Prompt Engineering  
- **Automation:** Playwright  
- **Language:** Python  
- **Tools:** Git, VS Code  

---

## 📌 Example Workflow

**User Input:**

Order chicken biryani under ₹250


**System Execution:**
- Understands intent using LLM  
- Opens food delivery platforms  
- Searches and extracts results  
- Displays relevant options  

---

## ⚙️ Installation

```bash
git clone https://github.com/your-username/tara-ai.git
cd tara-ai

pip install -r requirements.txt
playwright install
▶️ Running the Project
uvicorn backend.main:app --reload
🚧 Project Status

This project is currently under development.
Core functionalities such as browser automation and LLM integration are being actively implemented.

🎯 Vision

To build a unified AI assistant that reduces user effort by automating tasks, aggregating information, and enabling seamless interaction with real-world digital platforms.

🤝 Contributions

This is a personal project currently under development. Contributions and suggestions are welcome in future iterations.

📌 Author

Sai Kiran Jallela
AI/ML Undergraduate | Aspiring AI Engineer
