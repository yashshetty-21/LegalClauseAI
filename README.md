# ⚖️ LegalClauseAI

**LegalClauseAI** is an AI-powered legal assistant designed to simplify complex legal documents, articles of the Indian Constitution, and IPC sections for the common citizen. It uses advanced OCR to read documents from images/PDFs and leverages LLMs (Gemini & Groq) to provide conversational legal guidance.


## ✨ Features

- **📄 Smart Document Analysis**: Upload PDFs, Word docs, or Images. The system extracts text using Tesseract OCR and provides a simplified summary.
- **💬 Legal Chatbot**: A specialized assistant trained to reference the **Indian Constitution (2024)** for answering user queries.
- **🎓 Learning Mode**:
  - **Law Explorer**: Simplified breakdown of Articles (14, 19, 21) and IPC sections.
  - **Case Scenarios**: Interactive "solve-a-case" challenges to test your legal knowledge.
  - **Exam Prep**: AI-generated structured answers for law students.
  - **Daily Legal Concept**: A new legal term explained every day.
- **📰 Legal News**: Real-time news feed integrated from national legal sources.
- **🔐 Secure Access**: Complete user authentication system (Login/Register).

---

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Database**: MongoDB (Flask-PyMongo)
- **AI Models**: 
  - Google Gemini 1.5 Flash (Primary)
  - Groq (Llama 3.3 70B) (Fallback/Analysis)
- **OCR**: Tesseract OCR
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)