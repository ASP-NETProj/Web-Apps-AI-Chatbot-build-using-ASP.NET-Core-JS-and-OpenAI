````markdown
# ASP.NET Core Chatbot UI (with OpenAI GPT-4o Backend)

This project is a simple and attractive chatbot web application built using **ASP.NET Core MVC** on the frontend and **OpenAI GPT-4o** as the backend AI model.

---

## Features

- Clean and modern chatbot UI
- Conversational memory (keeps the conversation context)
- Simple and minimal backend integration
- Uses `ChatClient` from the OpenAI .NET SDK
- Fully responsive chat bubble interface

---

## Requirements

| Component | Version |
|---------|---------|
| .NET SDK | 6 / 7 / 8 supported |
| OpenAI API Key | Required |

---

## Setup

### 1. Clone the Repository

```sh
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo
````

### 2. Set Environment Variable for OpenAI Key

**Windows (PowerShell)**:

```sh
setx OPENAI_API_KEY "your_api_key_here"
```

**Linux / Mac**:

```sh
export OPENAI_API_KEY="your_api_key_here"
```

---

## Project Structure

```
/Controllers
    ChatController.cs
/Models
    MessageDto.cs
/Views
    /Chat
        Index.cshtml
/wwwroot
    /css
        chat.css
Program.cs
```

---

## How to Run

```sh
dotnet run
```

Then open your browser:

```
http://localhost:5000/chat
```

(or the HTTPS equivalent shown in console)

---

## Chat UI Preview

The chatbot UI displays:

* **User messages** on the right (blue bubbles)
* **AI replies** on the left (light grey bubbles)

---

## Example Message Flow

User types a message → sent via AJAX → backend sends request to GPT → reply is returned and displayed automatically in UI.

---
