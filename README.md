# URL-Based RAG Chatbot 🤖

This project is a **Retrieval-Augmented Generation (RAG) chatbot** that extracts information from any given **URL** and allows users to ask questions in natural language. It leverages **LLMs** with Groq for fast inference and uses an embedding + retrieval pipeline to fetch relevant context before generating responses.

---

## ✨ Features
- Extracts and processes content directly from a given URL 🌐  
- Embeds webpage text for efficient retrieval 🔎  
- Uses Groq API for fast and accurate language generation ⚡  
- Interactive chatbot interface 💬  
- Secure API key handling with environment variables 🔐  

---

## Screenshots
<img width="951" height="448" alt="image" src="https://github.com/user-attachments/assets/9801a0e5-fe1d-4adc-83a7-cb55b5428233" />

<img width="954" height="448" alt="image" src="https://github.com/user-attachments/assets/33f6cd9e-fc16-4752-a105-bce3a5250886" />


## 📂 Project Structure
│── main.py # Application entry point
│── requirements.txt # Python dependencies
│── README.md # Project documentation
│── .env.example # Environment variable template

## 🛠️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Sudhanshu-Mishra0/URL-Based-RAG.git
   cd URL-Based-RAG

2. **Create a virtual environment**
    python -m venv venv
    source venv/bin/activate   # On Linux/Mac
    venv\Scripts\activate      # On Windows

3. **Install dependencies**
   pip install -r requirements.txt

4. **Run the Application**
   > streamlit run main.py
   
💻 Usage

* Run the chatbot script.
* Input a URL when prompted.
* Ask questions based on the webpage content.

🙌 Acknowledgements
* Groq
  - for blazing-fast inference
* LangChain
  - for RAG pipeline components
* Open-source community ❤️
