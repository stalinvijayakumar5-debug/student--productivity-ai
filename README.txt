Student Productivity AI - shared-data version

1. Install Node.js (v16 or newer): https://nodejs.org
2. In this folder run:   node server.js
3. Open http://localhost:3000
   Other devices on the same Wi-Fi: http://<your-computer-IP>:3000
   (student on one device, mentor on another)

All data is stored in data.json next to server.js (created automatically).
To put it online, host this folder on any Node host (Render, Railway, a VPS)
and keep data.json on persistent storage (set DATA_DIR if needed).

Notes: passwords are only base64 encoded (demo level). Add real authentication
before using with real students. The AI assistants use built-in rules; set
AI_ENDPOINT in js/assistant.js and js/mentor-ai.js to a backend route to use a real AI model.
