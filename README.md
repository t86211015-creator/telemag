<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0e1621" />
  <title>Telemag</title>
  <link rel="manifest" href="manifest.webmanifest" />
  <style>
    :root {
      --bg: #0e1621;
      --surface: #17212b;
      --accent: #5288c1;
      --text: #f5f5f5;
      --muted: #7f91a4;
      --bubble-out: #2b5278;
      --bubble-in: #182533;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      height: 100%;
      width: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      overflow: hidden;
    }

    .app {
      display: flex;
      flex-direction: column;
      height: 100%;
      max-width: 720px;
      margin: 0 auto;
      background: var(--bg);
      animation: fadeIn 0.25s ease-out;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 16px;
      background: var(--surface);
      border-bottom: 1px solid rgba(255, 255, 255, 0.06);
      flex-shrink: 0;
    }

    .brand {
      font-size: 20px;
      font-weight: 700;
      letter-spacing: 0.2px;
    }

    .status {
      font-size: 13px;
      color: var(--muted);
    }

    .messages {
      flex: 1;
      overflow-y: auto;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .msg {
      max-width: 82%;
      padding: 12px 15px;
      border-radius: 18px;
      font-size: 16px;
      line-height: 1.4;
      word-wrap: break-word;
      animation: pop 0.18s ease-out;
    }

    @keyframes pop {
      from { opacity: 0; transform: scale(0.96); }
      to { opacity: 1; transform: scale(1); }
    }

    .msg.out {
      align-self: flex-end;
      background: var(--bubble-out);
      border-bottom-right-radius: 6px;
    }

    .msg.in {
      align-self: flex-start;
      background: var(--bubble-in);
      border-bottom-left-radius: 6px;
    }

    .composer {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      background: var(--surface);
      border-top: 1px solid rgba(255, 255, 255, 0.06);
      flex-shrink: 0;
    }

    input[type="text"] {
      flex: 1;
      height: 48px;
      padding: 0 16px;
      border: none;
      border-radius: 24px;
      background: var(--bg);
      color: var(--text);
      font-size: 16px;
      outline: none;
    }

    input[type="text"]::placeholder {
      color: var(--muted);
    }

    button {
      height: 48px;
      min-width: 56px;
      padding: 0 18px;
      border: none;
      border-radius: 24px;
      background: var(--accent);
      color: #fff;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
    }

    button:active {
      transform: scale(0.96);
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="brand">Telemag</div>
      <div class="status" id="status">в сети</div>
    </header>

    <main class="messages" id="messages"></main>

    <form class="composer" id="form" autocomplete="off">
      <input type="text" id="input" placeholder="Сообщение..." />
      <button type="submit">➤</button>
    </form>
  </div>

  <script>
    const form = document.getElementById("form");
    const input = document.getElementById("input");
    const messages = document.getElementById("messages");
    const STORAGE_KEY = "telemag_messages_v1";

    function loadMessages() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
      } catch {
        return [];
      }
    }

    function saveMessages(list) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
    }

    function renderMessage(text, type) {
      const el = document.createElement("div");
      el.className = "msg " + type;
      el.textContent = text;
      messages.appendChild(el);
      messages.scrollTop = messages.scrollHeight;
    }

    const saved = loadMessages();
    saved.forEach((m) => renderMessage(m.text, m.type));

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const text = input.value.trim();
      if (!text) return;

      renderMessage(text, "out");
      saved.push({ text, type: "out" });
      saveMessages(saved);
      input.value = "";
      input.focus();
    });

    if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("./sw.js").catch(() => {});
    }
  </script>
</body>
</html> 
