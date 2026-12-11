📚 StudyMate AI – AI-Powered PDF Study Assistant

StudyMate AI is an intelligent PDF-based study assistant designed to make learning easier, faster, and more effective for students.

The system allows users to upload PDF study materials and interact with their content using Artificial Intelligence. Students can ask questions, generate summaries, and create quizzes directly from their uploaded documents.

Instead of manually searching through lengthy study materials, StudyMate AI helps students understand and revise their academic content efficiently.

🚀 Features

- 📄 PDF Upload: Upload PDF documents containing notes, textbooks, or study materials.
- 💬 AI Question Answering: Ask questions based on the uploaded PDF content and receive AI-generated answers.
- 📝 Automatic Summarization: Generate summaries of lengthy PDF documents to understand important concepts quickly.
- ❓ Quiz Generation: Automatically generate quizzes based on the uploaded study material to support self-assessment.
- ⚡ Interactive Interface: Simple and user-friendly interface for interacting with study materials.
- 🤖 AI-Powered Learning: Uses Google's Gemini AI to process document content and generate intelligent responses.

🛠️ Technologies Used

Technology| Purpose
Python| Backend development
Flask| Web application framework
HTML5| Frontend structure
CSS3| User interface styling
JavaScript| Frontend interactivity
Google Gemini API| AI-powered answers, summaries and quizzes
PyMuPDF (fitz)| Extracting text from PDF files
python-dotenv| Managing environment variables

📂 Project Structure

StudyMate-AI/
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
│
├── templates/
│   └── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        └── script.js

⚙️ Installation and Setup

Follow these steps to run StudyMate AI on your local machine.

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to the Project Folder

cd StudyMate-AI

3. Install Required Dependencies

pip install -r requirements.txt

4. Configure the Gemini API Key

Create a ".env" file in the project root directory and add your Gemini API key:

GEMINI_API_KEY=your_api_key_here

Get your API key from "Google AI Studio" (https://aistudio.google.com/).

Important: Never upload your actual API key or ".env" file to GitHub. Keep your API key private.

5. Run the Application

python app.py

6. Open in Browser

Visit the following address:

http://127.0.0.1:5000/

StudyMate AI is now ready to use!

📖 How to Use

1. Open the StudyMate AI web application.
2. Upload a PDF document containing your study material.
3. Wait for the system to extract the text from the document.
4. Enter questions related to the uploaded PDF and receive AI-generated answers.
5. Click the Generate Summary option to get a summarized version of the document.
6. Click the Generate Quiz option to create questions for practice and self-assessment.

🎯 Project Objectives

- To simplify the process of learning from lengthy PDF documents.
- To provide quick answers to students' academic questions.
- To reduce manual effort in preparing study notes and quizzes.
- To improve students' understanding and revision process.
- To make AI-powered educational assistance more accessible.

🌟 Future Enhancements

- Support for multiple PDF uploads.
- Chat history and saved conversations.
- Downloadable summaries and quizzes.
- Multiple-choice questions with automatic answer evaluation.
- Support for additional document formats.
- Improved contextual understanding of large documents.

🎓 Project Information

Details| Description
Project Name| StudyMate AI
Project Type| AI-Based Educational Web Application
Domain| Artificial Intelligence / Generative AI
Backend| Python Flask
Frontend| HTML, CSS, JavaScript
AI Integration| Google Gemini API
Development Context| HACKTHON 2026

👨‍💻 Development

StudyMate AI was developed as part of HACKTHON 2026, with the aim of exploring how Artificial Intelligence can transform traditional learning methods.

The project focuses on providing students with an interactive and intelligent platform to understand study materials, find answers, generate summaries, and practice through AI-generated quizzes.

Built with innovation, creativity, and AI-powered learning in mind.

---

⭐ If you find this project useful, consider giving this repository a star!
