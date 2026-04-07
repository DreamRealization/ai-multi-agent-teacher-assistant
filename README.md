
# 🚀 AI-Powered Multi-Agent Teacher Assistant System  
### ShikshaAI | Gemini | Firestore | MCP Integration  
🚀 Multi-Agent AI system for teachers using Gemini + Firestore | Assignments | Tasks | Lesson Generation | Real-world data

---

## 🧠 Overview  

This project is an **AI-powered Multi-Agent Teacher Assistant System** designed to automate and enhance teaching workflows using **LLMs, real-world data, and cloud persistence**.

It leverages a **multi-agent architecture** where specialized AI agents collaborate to handle tasks like:
- Assignment creation & grading  
- Lesson generation (multi-language)  
- Task & note management  
- Scheduling & calendar operations  
- Real-world data integration (World Bank + Google Trends)  

👉 Built using **Google Gemini, Firestore, and Agent-based orchestration**, this system simulates a real-world AI assistant for educators.

---

## 🎥 Demo  

👉 Watch the system in action:  
*(Add your video link here after uploading — Google Drive / Loom / YouTube)*  

Example:
```
https://your-demo-link.com
```

---

## 🏗️ System Architecture  

```
                     ┌──────────────────────────┐
                     │      Root Agent          │
                     │  (Orchestrator Layer)    │
                     └──────────┬───────────────┘
                                │
        ┌───────────────────────┼────────────────────────┐
        │                       │                        │
┌───────────────┐     ┌────────────────┐     ┌────────────────┐
│ Teaching Agent│     │ Calendar Agent │     │ Task Agent     │
│               │     │                │     │                │
│ Assignments   │     │ Scheduling     │     │ Tasks / Notes  │
│ Grading       │     │ Meetings       │     │ Productivity   │
└───────────────┘     └────────────────┘     └────────────────┘
                                │
                        ┌─────────────────────┐
                        │  ShikshaAI Agent    │
                        │ (Core Intelligence) │
                        │ Lesson Generation   │
                        │ MCP Data Tools      │
                        └─────────────────────┘
```

---

## ⚡ Key Features  

### 🤖 Multi-Agent Orchestration
- Intelligent routing of user queries to specialized agents  
- Modular, scalable architecture  

### 📚 AI Lesson Generation (ShikshaAI)
- Generates structured lessons (Explanation, Activity, Homework)  
- Supports **multiple languages**  
- Adapts to grade levels (1 → MSc)

### 📊 Real-World Data Integration (MCP)
- World Bank education statistics  
- Google Trends for trending topics  
- Data-driven teaching insights  

### 🗂️ Firestore Persistence Layer
- Full CRUD operations for:
  - Tasks  
  - Assignments  
  - Notes  
  - Lesson plans  

### 📅 Smart Scheduling
- Office hours management  
- Meeting scheduling  
- Availability checks  

### ✅ Productivity Management
- Task tracking (priority-based)  
- Notes with search functionality  
- Bulk task deletion  

---

## 🧰 Tech Stack  

| Category        | Technology |
|----------------|-----------|
| Language       | Python |
| LLM            | Google Gemini |
| Framework      | Google ADK (Agent Development Kit) |
| Database       | Google Cloud Firestore |
| Architecture   | Multi-Agent System |
| Data Sources   | World Bank API + Google Trends |
| Cloud          | Google Cloud Platform |

---

## 📂 Project Structure  

```
├──agent.py     # Core system (Agents + Firestore + Tools)
├── README.md
```

---

## 🔧 Core Components  

### 1. Firestore Service Layer  
- Handles all database operations  
- Generic CRUD + domain-specific functions  
- Supports tasks, assignments, notes, lessons  

---

### 2. Teaching Agent  
Handles:
- Assignment creation  
- Listing & deletion  
- Automated grading  

---

### 3. Calendar Agent  
Handles:
- Office hours scheduling  
- Meeting creation  
- Availability checks  

---

### 4. Task Agent  
Handles:
- Task management  
- Notes creation & search  
- Bulk task operations  
- Productivity tracking  

---

### 5. ShikshaAI Agent (Core Innovation 🚀)  
Handles:
- AI lesson generation  
- Multi-language explanations  
- Data-driven insights using MCP  

---

### 6. Root Agent (Orchestrator)  
- Routes user queries to correct agent  
- Supports multi-step workflows  
- Enables agent collaboration  

---

## 🔄 Example Workflows  

### 📌 1. Trend-Based Lesson Creation  
- Fetch trending topics  
- Generate lesson on trending subject  

### 📌 2. Data-Driven Assignment  
- Fetch real education stats  
- Create assignment using real-world data  

### 📌 3. Productivity Workflow  
- Create assignment  
- Add reminder task  
- Schedule teaching session  

---

## 🎯 Use Cases  

- 👩‍🏫 Teachers automating repetitive tasks  
- 🏫 Educational institutions building AI assistants  
- 📊 Data-driven lesson planning  
- 🤖 AI-powered productivity systems  

---

## 🚀 How to Run  

### 1. Clone Repository
```
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install Dependencies
```
pip install -r requirements.txt
```

### 3. Setup Google Cloud
- Enable Firestore  
- Setup credentials  
- Configure environment variables  

### 4. Run Application
```
python agent.py
```

---

## 📊 Sample Capabilities  

- "Create assignment for Math class"  
- "Generate lesson for Science Grade 5 Photosynthesis"  
- "Show trending education topics"  
- "Add task to prepare lecture"  
- "Schedule office hours"  

---

## 🔮 Future Improvements  

- 🌐 Web UI (Streamlit / React Dashboard)  
- 🔐 Authentication & user roles  
- 🔍 Vector search for notes (semantic search)  
- 📈 Analytics dashboard for teachers  
- 📱 Mobile integration  

---

## 💡 Why This Project Matters  

This project demonstrates:
- Real-world application of **AI agents**  
- Integration of **LLMs + structured data systems**  
- Scalable backend design  
- Product-thinking beyond just coding  

---

## 👨‍💻 Author  

**Dhyan Jain**  
Business Analyst | Data & AI Enthusiast  

---

## ⭐ If you found this interesting  
Give this repo a ⭐ and connect with me on LinkedIn!
