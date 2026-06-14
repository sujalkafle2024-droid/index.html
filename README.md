# index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nova AI Assistant</title>
    <meta name="theme-color" content="#131314">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <link rel="manifest" href="manifest.json">
    
    <style>
        :root {
            --bg-color: #131314;
            --sidebar-bg: #1e1f20;
            --chat-bg: #131314;
            --text-color: #e3e3e3;
            --input-bg: #282a2d;
            --user-msg-bg: #2a2b2d;
            --ai-accent: #4b90ff;
            --border-color: #444746;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            height: 100vh;
            overflow: hidden;
        }

        .sidebar {
            width: 260px;
            background-color: var(--sidebar-bg);
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            border-right: 1px solid var(--border-color);
        }

        .new-chat-btn {
            background: #1a1a1a;
            color: white;
            border: 1px solid var(--border-color);
            padding: 12px;
            border-radius: 30px;
            cursor: pointer;
            font-weight: 600;
            transition: 0.3s;
            text-align: center;
        }

        .new-chat-btn:hover {
            background: #2b2b2b;
            border-color: var(--ai-accent);
        }

        .sidebar-footer {
            font-size: 12px;
            color: #80868b;
            text-align: center;
        }

        .main-chat {
            flex: 1;
            display: flex;
            flex-direction: column;
            background-color: var(--chat-bg);
            position: relative;
        }

        .header {
            padding: 20px;
            font-size: 20px;
            font-weight: bold;
            color: var(--ai-accent);
            border-bottom: 1px solid rgba(255,255,255,0.05);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        /* Install Button for Mobile browser navigation */
        .install-btn {
            background: var(--ai-accent);
            color: black;
            border: none;
            padding: 6px 12px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: bold;
            cursor: pointer;
            display: none; /* Shows up via JS if installable */
        }

        .chat-container {
            flex: 1;
            padding: 30px 15%;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .chat-container::-webkit-scrollbar { width: 6px; }
        .chat-container::-webkit-scrollbar-thumb { background: var(--input-bg); border-radius: 4px; }

        .welcome-screen {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
            text-align: center;
            gap: 10px;
        }

        .welcome-screen h1 {
            font-size: 32px;
            background: linear-gradient(45deg, #4b90ff, #ff758f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .message { display: flex; gap: 15px; max-width: 85%; animation: fadeIn 0.3s ease; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
        .message.user { align-self: flex-end; flex-direction: row-reverse; }
        .message.ai { align-self: flex-start; }

        .avatar {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 13px;
            flex-shrink: 0;
        }
        .user .avatar { background-color: #5f6368; }
        .ai .avatar { background: linear-gradient(45deg, #4b90ff, #a370ff); color: white; }

        .text-bubble { padding: 12px 18px; border-radius: 18px; line-height: 1.5; font-size: 15px; word-break: break-word; }
        .user .text-bubble { background-color: var(--user-msg-bg); border-top-right-radius: 4px; }
        .ai .text-bubble { background-color: transparent; }

        .typing-dots { display: flex; gap: 5px; padding: 10px; }
        .dot { width: 8px; height: 8px; background: var(--ai-accent); border-radius: 50%; animation: bounce 1.4s infinite ease-in-out both; }
        .dot:nth-child(1) { animation-delay: -0.32s; }
        .dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes bounce { 0%, 80%, 100% { transform: scale(0); } 40% { transform: scale(1.0); } }

        .input-area { padding: 20px 15%; background-color: var(--chat-bg); }
        .input-wrapper { display: flex; background-color: var(--input-bg); border-radius: 30px; padding: 10px 20px; align-items: center; }
        .input-wrapper input { flex: 1; background: none; border: none; outline: none; color: var(--text-color); font-size: 16px; }
        .send-btn { background: none; border: none; color: var(--ai-accent); cursor: pointer; font-weight: bold; font-size: 16px; }

        @media (max-width: 768px) {
            .sidebar { display: none; }
            .chat-container { padding: 20px 5%; }
            .input-area { padding: 10px 5%; }
            .welcome-screen h1 { font-size: 26px; }
        }
    </style>
</head>
<body>

    <div class="sidebar">
        <button class="new-chat-btn" onclick="resetChat()">+ New Chat</button>
        <div class="sidebar-footer">Nova AI App v1.0</div>
    </div>

    <div class="main-chat">
        <div class="header">
            <span>Nova AI</span>
            <button class="install-btn" id="installBtn">Install App</button>
        </div>

        <div class="chat-container" id="chatContainer">
            <div class="welcome-screen" id="welcomeScreen">
                <h1>Hello, Creator</h1>
                <p>How can I help you build today?</p>
            </div>
        </div>

        <div class="input-area">
            <div class="input-wrapper">
                <input type="text" id="userInput" placeholder="Ask Nova something..." onkeypress="handleKeyPress(event)">
                <button class="send-btn" onclick="sendMessage()">Send</button>
            </div>
        </div>
    </div>

    <script>
        const chatContainer = document.getElementById('chatContainer');
        const userInput = document.getElementById('userInput');
        const welcomeScreen = document.getElementById('welcomeScreen');
        const installBtn = document.getElementById('installBtn');

        const aiBrain = {
            "hello": "Hello! I am Nova, your personal mobile AI assistant.",
            "hi": "Hi! Ready to chat right from your phone?",
            "how are you": "I am working perfectly as a mobile web app interface!",
            "who created you": "You configured me to run directly on your smartphone screen!"
        };

        function handleKeyPress(event) { if (event.key === 'Enter') sendMessage(); }

        function sendMessage() {
            const text = userInput.value.trim();
            if (!text) return;
            if (welcomeScreen) welcomeScreen.remove();

            renderMessage(text, 'user');
            userInput.value = '';

            const loaderId = showTypingIndicator();
            setTimeout(() => {
                removeTypingIndicator(loaderId);
                renderMessage(fetchSmartReply(text), 'ai');
            }, 800);
        }

        function renderMessage(text, sender) {
            const messageDiv = document.createElement('div');
            messageDiv.classList.add('message', sender);
            messageDiv.innerHTML = `
                <div class="avatar">${sender === 'user' ? 'U' : 'AI'}</div>
                <div class="text-bubble">${text}</div>
            `;
            chatContainer.appendChild(messageDiv);
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        function showTypingIndicator() {
            const id = 'loader-' + Date.now();
            const loaderDiv = document.createElement('div');
            loaderDiv.classList.add('message', 'ai');
            loaderDiv.setAttribute('id', id);
            loaderDiv.innerHTML = `
                <div class="avatar">AI</div>
                <div class="text-bubble"><div class="typing-dots"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div></div>
            `;
            chatContainer.appendChild(loaderDiv);
            chatContainer.scrollTop = chatContainer.scrollHeight;
            return id;
        }

        function removeTypingIndicator(id) { const el = document.getElementById(id); if (el) el.remove(); }
        function fetchSmartReply(input) {
            const clean = input.toLowerCase().replace(/[^\w\s]/gi, '');
            for (let key in aiBrain) { if (clean.includes(key)) return aiBrain[key]; }
            return "Awesome! Your mobile installation template layout is working flawlessly.";
        }
        function resetChat() {
            chatContainer.innerHTML = `<div class="welcome-screen" id="welcomeScreen"><h1>Hello, Creator</h1><p>How can I help you build today?</p></div>`;
        }

        // --- PWA Installation Setup Script ---
        let deferredPrompt;
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            installBtn.style.display = 'block'; // Show installation option
        });

        installBtn.addEventListener('click', async () => {
            if (deferredPrompt) {
                deferredPrompt.prompt();
                const { outcome } = await deferredPrompt.userChoice;
                if (outcome === 'accepted') installBtn.style.display = 'none';
                deferredPrompt = null;
            }
        });

        // Register dummy service worker for PWA requirement
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('sw.js').catch(() => {});
        }
    </script>
</body>
</html>

