RAG Chatbot

A full-stack retrieval-augmented generation (RAG) chatbot that lets you upload documents and ask natural language questions about them.

How it works:

1. Upload PDF,TXT, or MD files through the web UI

2. Documents are chunked, embedded, and stored in ChromaDB

3. Questions are embedded and matched against stored chunks via semantic search

Visual Demonstration:

<img width="1470" height="956" alt="UI:Results" src="https://github.com/user-attachments/assets/41fdb4aa-e3f3-4dac-bf3c-70a8d89c5759" />

<img width="855" height="187" alt="Startup" src="https://github.com/user-attachments/assets/2000ab48-a1cb-42da-9336-df510454813c" />

How to run the program locally:

You’ll need Git, Python 3.11, and a [Groq API key](https://console.groq.com/keys). The commands below are for macOS and Linux.

1. Clone the repository and open the project directory.

   ```bash
   git clone https://github.com/ferntellez/Rag-Chatbot.git
   cd Rag-Chatbot
   ```

2. Create a virtual environment and install the dependencies.

   ```bash
   python3.11 -m venv venv
   source venv/bin/activate
   python -m pip install -r requirements.txt
   ```

3. Create a file named `.env` in the project root, next to `app.py`. Replace the placeholder with your Groq API key.

   ```.env
   GROQ_API_KEY=your_groq_api_key_here
   ```

4. Start the Flask server.

   ```bash
   PORT=8000 python app.py
   ```

5. Open [http://localhost:8000](http://localhost:8000). Upload a PDF with selectable text, a `.txt` file, or a Markdown file. Wait for the upload confirmation, then ask a question the document answers.

6. **Try a cybersecurity question.** Upload `sample.txt`, which contains this
   example policy: “Employees must report suspected phishing emails to the
   security team within one hour of discovery.”

   Ask **How soon must employees report a suspected phishing email?**

   The answer should say **within one hour of discovery** and list
   `sample.txt` under **Sources**.
