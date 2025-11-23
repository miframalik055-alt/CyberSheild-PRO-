# CyberSheild-PRO-
AI-powered Cyber Defense toolkit frontend + demo (optional)
// Show CLI section
function openTerminal() {
    document.getElementById("terminalSection").classList.remove("hidden");
    document.getElementById("terminalInput").focus();
}

// Hide CLI section
function closeTerminal() {
    document.getElementById("terminalSection").classList.add("hidden");
}

// CLI Logic
let output = document.getElementById("terminalOutput");
let input = document.getElementById("terminalInput");

input.addEventListener("keydown", function (e) {
    if (e.key === "Enter") {
        let val = input.value.trim();
        input.value = "";

        let response = "";

        switch (val) {
            case "1": response = "🔒 Hidden Mode Activated!"; break;
            case "2": response = "💬 Secure Messaging PRO Loaded."; break;
            case "3": response = "📞 Fake Call Scheduled."; break;
            case "4": response = "🌐 Switching Online/Offline Mode..."; break;
            case "5": response = "☁️ Cloud Backup in Progress..."; break;
            case "6": response = "🤖 AI Advisor: Analyzing system behavior..."; break;
            case "7": response = "❌ Exiting Cyber Shield PRO."; break;
            default: response = "⚠️ Invalid Option. Try again.";
        }

        output.innerHTML += `<pre>${response}</pre>`;
        output.scrollTop = output.scrollHeight;
    }
});
/* Global */
body {
    margin: 0;
    background: #0d1117;
    color: #c9d1d9;
    font-family: 'Segoe UI', sans-serif;
}

/* Hero Section */
.hero {
    text-align: center;
    padding: 80px 20px;
    background: linear-gradient(135deg, #1f6feb, #8b949e);
    color: white;
}

.start-btn {
    padding: 14px 30px;
    font-size: 18px;
    border: none;
    background: #0d1117;
    color: white;
    border-radius: 6px;
    margin-top: 20px;
    cursor: pointer;
    transition: 0.3s;
}

.start-btn:hover {
    background: #161b22;
}

/* Modules Section */
.modules {
    padding: 50px 20px;
    text-align: center;
}

.module-grid {
    margin-top: 30px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
}

.module-card {
    background: #161b22;
    padding: 25px;
    border-radius: 12px;
    border: 1px solid #30363d;
    transition: 0.3s;
}

.module-card:hover {
    transform: translateY(-7px);
    border-color: #58a6ff;
}

/* Terminal Section */
.terminal {
    background: #000;
    padding: 40px;
    margin: 40px;
    border-radius: 10px;
    border: 1px solid #00ff6a;
}

#terminalOutput pre {
    color: #00ff6a;
    font-size: 16px;
    overflow-x: auto;
}

#terminalInput {
    width: 100%;
    padding: 12px;
    font-size: 16px;
    background: #0d0d0d;
    border: 1px solid #00ff6a;
    color: #00ff6a;
    margin-top: 20px;
}

.hidden {
    display: none;
}

.close-btn {
    margin-top: 20px;
    padding: 10px 20px;
    background: #222;
    color: #00ff6a;
    border: 1px solid #00ff6a;
    cursor: pointer;
    border-radius: 5px;
}

.close-btn:hover {
    background: #00ff6a;
    color: black;
}

/* Footer */
footer {
    margin-top: 50px;
    text-align: center;
    padding: 20px;
    background: #161b22;
    border-top: 1px solid #30363d;
}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cyber Shield PRO</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- HERO SECTION -->
    <header class="hero">
        <h1>Cyber Shield PRO</h1>
        <p>Your Ultimate Digital Protection Suite</p>
        <button class="start-btn" onclick="openTerminal()">Launch CLI Demo</button>
    </header>

    <!-- MODULE SECTION -->
    <section class="modules">
        <h2>System Modules</h2>

        <div class="module-grid">

            <div class="module-card">
                <h3>🔒 Hidden Mode</h3>
                <p>Hide sensitive files and folders with stealth protection.</p>
            </div>

            <div class="module-card">
                <h3>💬 Secure Messaging PRO</h3>
                <p>Military-grade encrypted message protection.</p>
            </div>

            <div class="module-card">
                <h3>📞 Fake Call PRO</h3>
                <p>Trigger realistic incoming call simulations.</p>
            </div>

            <div class="module-card">
                <h3>🌐 Online / Offline Control</h3>
                <p>Toggle internet access for apps and services.</p>
            </div>

            <div class="module-card">
                <h3>☁️ Cloud Backup PRO</h3>
                <p>Secure encrypted cloud file backup.</p>
            </div>

            <div class="module-card">
                <h3>🤖 AI Security Advisor</h3>
                <p>Smart threat analysis & recommendations.</p>
            </div>

        </div>
    </section>

    <!-- TERMINAL SIMULATOR -->
    <section id="terminalSection" class="terminal hidden">
        <h2>Cyber Shield PRO — CLI Simulator</h2>

        <div id="terminalOutput">
<pre>
Cyber Shield PRO v1.0
--------------------------------
1. Hidden Mode
2. Secure Messaging PRO
3. Fake Call PRO
4. Online/Offline Control
5. Cloud Backup PRO
6. AI Security Advisor
7. Exit

Enter a choice:
</pre>
        </div>

        <input id="terminalInput" placeholder="Type a number and press Enter...">
        <button class="close-btn" onclick="closeTerminal()">Close</button>
    </section>

    <footer>
        © 2025 Cyber Shield PRO — All rights reserved.
    </footer>

<script src="script.js"></script>
</body>
</html>