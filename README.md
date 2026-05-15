# AI-Powered Email Reply Generator

An AI-driven web application that automatically generates context-aware email replies using the Google Gemini API (Flash 2.5).
Built with **Spring Boot** for backend processing, **React + Vite** for the frontend, and a **Chrome Extension** for seamless Gmail integration.

---

## 🚀 Features

* ✉️ **Smart Email Replies** – Automatically generate professional and context-aware responses.
* 🤖 **Google Gemini Flash 2.5 Integration** – Uses AI to create natural and relevant replies.
* 🌐 **Modern Web Interface** – Clean and responsive React-based UI.
* ⚡ **Fast & Secure** – REST APIs powered by Spring Boot with secure API key handling.
* 🖱️ **One-Click Gmail Integration** – Generate and insert replies directly into Gmail compose/reply windows.
* 🎨 **Tone Selection** – Generate replies in different tones such as Friendly, Professional, or Formal.
* 🔌 **Chrome Extension Support** – AI reply button integrated inside Gmail.

---

# 🛠️ Tech Stack

## Backend

* Java 23
* Spring Boot 3+
* Spring Web
* WebClient
* Google Gemini API (Flash 2.5)
* Maven

## Frontend

* React.js
* Vite
* JavaScript (ES6)
* HTML5
* CSS3
* Fetch API

## Browser Extension

* Chrome Extension (Manifest V3)
* Vanilla JavaScript
* Gmail DOM Integration

---

# 📂 Project Structure

```bash
AI-Email-Reply-Generator/
│
├── email-writer-react/        # React Frontend
│   ├── src/
│   ├── public/
│   └── package.json
│
├── email-writer-ext/          # Chrome Extension
│   ├── manifest.json
│   ├── content.js
│   └── content.css
│
├── email-writer/              # Spring Boot Backend
│   ├── src/main/java/
│   ├── src/main/resources/
│   └── pom.xml
│
└── README.md
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/ai-email-reply-generator.git
cd ai-email-reply-generator
```

---

# 🔧 Backend Setup (Spring Boot)

## Navigate to Backend Folder

```bash
cd email-writer
```

## Configure Gemini API Key

Open:

```bash
src/main/resources/application.properties
```

Add:

```properties
gemini.api.url=YOUR_GEMINI_API_URL
gemini.api.key=YOUR_GEMINI_API_KEY
```

## Run the Backend

Using Maven:

```bash
./mvnw spring-boot:run
```

Or directly from IntelliJ IDEA.

Backend runs on:

```bash
http://localhost:8080
```

---

# 💻 Frontend Setup (React + Vite)

## Navigate to Frontend Folder

```bash
cd email-writer-react
```

## Install Dependencies

```bash
npm install
```

## Start Frontend

```bash
npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

# 🌐 Chrome Extension Setup

## Navigate to Extension Folder

```bash
cd email-writer-ext
```

## Load Extension in Chrome

1. Open Chrome
2. Go to:

```bash
chrome://extensions/
```

3. Enable **Developer Mode**
4. Click **Load Unpacked**
5. Select the `email-writer-ext` folder

The extension will now appear in Gmail.

---

# ▶️ How It Works

1. User opens Gmail and clicks Reply.
2. Chrome extension injects the **AI Reply** button.
3. Email content is captured from Gmail.
4. Request is sent to Spring Boot backend.
5. Backend sends prompt to Gemini API.
6. Gemini generates a contextual reply.
7. Generated response is inserted into the compose box.


---

# 🔌 API Endpoint

## Generate Email Reply

### POST Request

```http
POST /api/email/generate
```

### Request Body

```json
{
  "emailContent": "Can we schedule a meeting tomorrow?",
  "tone": "professional"
}
```

### Sample Response

```json
{
  "reply": "Thank you for reaching out. Yes, tomorrow works for me. Please let me know your preferred time."
}
```

---

# 🧠 Prompt Engineering

The backend dynamically builds prompts based on:

* Original email content
* Selected tone
* Context-awareness
* Professional formatting

This helps Gemini generate accurate and natural responses.

---


