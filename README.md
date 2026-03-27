# Cratchy Chatbot

**Cratchy Chatbot** is a sleek, modern, and responsive AI web application built using **Vanilla JavaScript, HTML5, and CSS3**. It communicates directly with Google's **Gemini AI API** to provide intelligent, human-like text and image-based responses.

---

## Features

- **Real-time AI Conversational Context:** Seamlessly holds context using active chat history arrays.
- **Multimodal Support:** Allows users to upload images and text files, analyzing them using Gemini's visual models.
- **Dynamic Typing Effect:** Smooth sequential text generation for realistic bot interactions.
- **Abort Mechanism:** Includes a Stop feature using `AbortController` to halt unwanted AI API streams instantly.
- **Sleek Visual Theming:** Persistent native Dark & Light themes using localized CSS variables.
- **Suggestion Prompts:** One-click quick action suggestions to expedite queries.

---

## Tech Stack & Concepts Utilized

- **Core Languages:** HTML5, CSS3, ES6+ JavaScript.
- **API Protocol:** `fetch()` (POST requests using standard JSON headers).
- **UI States:** State-driven CSS design (active-chat contexts toggle elements seamlessly without structural resets).
- **File Handling:** Native `FileReader` to stream media as Base64 binaries.

---

## How To Run This Project Locally

1.  **Clone the Repository:**

    ```bash
    git clone [https://github.com/YOUR_USERNAME/cratchy-chatbot.git](https://github.com/YOUR_USERNAME/cratchy-chatbot.git)
    cd cratchy-chatbot
    ```

2.  **Insert Your API Key:**
    Open `app.js` and update the `API_KEY` placeholder with your secure Google Gemini API token:

    ```javascript
    const API_KEY = "YOUR_REAL_API_KEY_HERE";
    ```

3.  **Run with Live Server:**
    Open the `index.html` using **Live Server** extension in VS Code.

---

## Project Previews

> _Tip: Replace these placeholders with your screenshots or GIFs to make it super impressive!_

#### Dark Theme Grid & Chat Flow

<img width="1556" height="795" alt="Screenshot from 2026-03-27 13-11-43" src="https://github.com/user-attachments/assets/639c4dc7-3a0d-4d25-8680-42a7afa54091" />

#### Responsive Lightweight Previews

<img width="517" height="774" alt="Screenshot from 2026-03-27 13-13-49" src="https://github.com/user-attachments/assets/80acee61-1ded-4c95-a40f-471934c5cb22" />

---

## License

This project is open-source and available under the [MIT License](LICENSE).
