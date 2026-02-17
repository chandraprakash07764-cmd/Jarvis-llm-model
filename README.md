<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JARVIS Mobile Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --electric-blue: #00bfff;
            --deep-orange: #ff8c00;
            --bright-cyan: #00ffff;
            --dark-bg: #0a0e27;
            --darker-bg: #050812;
            --text-primary: #ffffff;
            --text-secondary: #a0a0a0;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            font-family: 'Courier New', monospace;
            background: linear-gradient(135deg, var(--darker-bg) 0%, var(--dark-bg) 100%);
            color: var(--text-primary);
        }

        .container {
            width: 100%;
            height: 100%;
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            grid-template-rows: 1fr auto;
            gap: 15px;
            padding: 20px;
            position: relative;
            perspective: 1000px;
        }

        /* Left Panel - Telemetry */
        .left-panel {
            grid-column: 1;
            grid-row: 1;
            background: rgba(10, 14, 39, 0.6);
            backdrop-filter: blur(10px);
            border: 1px solid var(--electric-blue);
            border-radius: 15px;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
            transform: translateY(0);
            transition: transform 0.3s ease;
        }

        .left-panel:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 191, 255, 0.3);
        }

        .stat-block {
            background: rgba(0, 191, 255, 0.05);
            border-left: 3px solid var(--electric-blue);
            padding: 15px;
            border-radius: 8px;
            animation: glowPulse 3s ease-in-out infinite;
        }

        .stat-label {
            font-size: 12px;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 8px;
        }

        .stat-value {
            font-size: 24px;
            color: var(--bright-cyan);
            font-weight: bold;
            margin-bottom: 8px;
        }

        .progress-bar {
            width: 100%;
            height: 8px;
            background: rgba(0, 191, 255, 0.1);
            border-radius: 4px;
            overflow: hidden;
            position: relative;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--electric-blue), var(--bright-cyan));
            border-radius: 4px;
            width: 45%;
            animation: fluctuate 2s ease-in-out infinite;
            box-shadow: 0 0 10px var(--electric-blue);
        }

        @keyframes glowPulse {
            0%, 100% { box-shadow: inset 0 0 10px rgba(0, 191, 255, 0.1); }
            50% { box-shadow: inset 0 0 20px rgba(0, 191, 255, 0.3); }
        }

        @keyframes fluctuate {
            0%, 100% { width: 45%; }
            50% { width: 52%; }
        }

        /* Center - Arc Reactor */
        .center-panel {
            grid-column: 2;
            grid-row: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 20px;
            position: relative;
        }

        .reactor-container {
            position: relative;
            width: 200px;
            height: 200px;
            display: flex;
            justify-content: center;
            align-items: center;
            animation: floatReactor 4s ease-in-out infinite;
        }

        @keyframes floatReactor {
            0%, 100% { transform: translateY(0px) scale(1); }
            50% { transform: translateY(-15px) scale(1.05); }
        }

        .arc-reactor {
            width: 100%;
            height: 100%;
            position: relative;
        }

        .reactor-core {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, rgba(0, 255, 255, 0.8), rgba(0, 191, 255, 0.3), rgba(5, 8, 18, 0.9));
            box-shadow: 0 0 30px var(--bright-cyan), 0 0 60px var(--electric-blue), inset -20px -20px 40px rgba(0, 0, 0, 0.5);
            animation: reactorPulse 2s ease-in-out infinite;
            position: relative;
            overflow: hidden;
        }

        .reactor-core::before {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: conic-gradient(from 0deg, transparent, var(--bright-cyan), transparent);
            animation: rotate 8s linear infinite;
        }

        @keyframes reactorPulse {
            0%, 100% { 
                box-shadow: 0 0 30px var(--bright-cyan), 0 0 60px var(--electric-blue), inset -20px -20px 40px rgba(0, 0, 0, 0.5);
            }
            50% { 
                box-shadow: 0 0 50px var(--bright-cyan), 0 0 100px var(--electric-blue), inset -20px -20px 40px rgba(0, 0, 0, 0.8);
            }
        }

        .reactor-core.active {
            animation: reactorPulseActive 0.5s ease-in-out infinite;
        }

        @keyframes reactorPulseActive {
            0%, 100% { 
                box-shadow: 0 0 40px var(--bright-cyan), 0 0 80px var(--electric-blue);
            }
            50% { 
                box-shadow: 0 0 60px var(--bright-cyan), 0 0 120px var(--electric-blue);
            }
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .equalizer {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
        }

        .equalizer-bar {
            position: absolute;
            width: 4px;
            height: 30px;
            background: linear-gradient(180deg, var(--electric-blue), var(--bright-cyan));
            left: 50%;
            top: 50%;
            transform-origin: 50% 80px;
            border-radius: 2px;
            box-shadow: 0 0 10px var(--electric-blue);
            animation: barHeightDefault 0.5s ease-in-out infinite;
        }

        @keyframes barHeightDefault {
            0%, 100% { height: 15px; }
            50% { height: 35px; }
        }

        .progress-ring {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 180px;
            height: 180px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 20px;
            color: var(--bright-cyan);
            font-weight: bold;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .progress-ring.active {
            opacity: 1;
        }

        /* Right Panel - Intelligence/Output */
        .right-panel {
            grid-column: 3;
            grid-row: 1;
            background: rgba(10, 14, 39, 0.6);
            backdrop-filter: blur(10px);
            border: 1px solid var(--bright-cyan);
            border-radius: 15px;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
            transform: translateY(0);
            transition: transform 0.3s ease;
        }

        .right-panel:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 255, 255, 0.3);
        }

        .terminal-line {
            font-size: 12px;
            color: var(--electric-blue);
            line-height: 1.6;
            word-break: break-word;
            animation: typeOut 0.05s steps(1) forwards;
        }

        .terminal-cursor {
            display: inline-block;
            width: 2px;
            height: 14px;
            background: var(--bright-cyan);
            margin-left: 2px;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 50%, 100% { opacity: 1; }
            51%, 99% { opacity: 0; }
        }

        @keyframes typeOut {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .status-indicator {
            display: inline-block;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: var(--bright-cyan);
            margin-right: 8px;
            animation: pulse 1.5s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        /* Bottom - Command Center */
        .bottom-panel {
            grid-column: 1 / -1;
            grid-row: 2;
            background: rgba(10, 14, 39, 0.7);
            backdrop-filter: blur(10px);
            border: 1px solid var(--electric-blue);
            border-radius: 15px;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 15px;
        }

        .command-input-wrapper {
            display: flex;
            align-items: center;
            gap: 10px;
            flex: 0 1 600px;
            background: rgba(0, 191, 255, 0.05);
            border: 2px solid var(--electric-blue);
            border-radius: 12px;
            padding: 12px 16px;
            transition: all 0.3s ease;
        }

        .command-input-wrapper:focus-within {
            border-color: var(--bright-cyan);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.4);
            background: rgba(0, 255, 255, 0.08);
        }

        #commandInput {
            flex: 1;
            background: transparent;
            border: none;
            color: var(--text-primary);
            font-family: 'Courier New', monospace;
            font-size: 14px;
            outline: none;
        }

        #commandInput::placeholder {
            color: var(--text-secondary);
        }

        .control-icons {
            display: flex;
            gap: 10px;
        }

        .icon-btn {
            width: 40px;
            height: 40px;
            border-radius: 8px;
            background: rgba(0, 191, 255, 0.2);
            border: 1px solid var(--electric-blue);
            color: var(--electric-blue);
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 18px;
            transition: all 0.3s ease;
            position: relative;
        }

        .icon-btn:hover {
            background: rgba(0, 255, 255, 0.3);
            border-color: var(--bright-cyan);
            color: var(--bright-cyan);
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.4);
            transform: scale(1.1);
        }

        .icon-btn.active {
            background: var(--bright-cyan);
            color: var(--dark-bg);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.8);
        }

        /* Loading indicators */
        .loading-dots {
            display: inline-flex;
            gap: 4px;
            margin-left: 8px;
        }

        .loading-dot {
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--electric-blue);
            animation: loadingBounce 1.4s infinite;
        }

        .loading-dot:nth-child(1) { animation-delay: 0s; }
        .loading-dot:nth-child(2) { animation-delay: 0.2s; }
        .loading-dot:nth-child(3) { animation-delay: 0.4s; }

        @keyframes loadingBounce {
            0%, 100% { opacity: 0.4; transform: translateY(0); }
            50% { opacity: 1; transform: translateY(-8px); }
        }

        /* Scrollbar styling */
        .left-panel::-webkit-scrollbar,
        .right-panel::-webkit-scrollbar {
            width: 6px;
        }

        .left-panel::-webkit-scrollbar-track,
        .right-panel::-webkit-scrollbar-track {
            background: rgba(0, 191, 255, 0.1);
            border-radius: 3px;
        }

        .left-panel::-webkit-scrollbar-thumb,
        .right-panel::-webkit-scrollbar-thumb {
            background: var(--electric-blue);
            border-radius: 3px;
        }

        .left-panel::-webkit-scrollbar-thumb:hover,
        .right-panel::-webkit-scrollbar-thumb:hover {
            background: var(--bright-cyan);
        }

        /* Contextual prompt */
        .contextual-prompt {
            position: fixed;
            bottom: 100px;
            right: 20px;
            background: rgba(10, 14, 39, 0.95);
            border: 2px solid var(--electric-blue);
            border-radius: 12px;
            padding: 15px;
            max-width: 300px;
            color: var(--text-primary);
            font-size: 13px;
            line-height: 1.6;
            display: none;
            animation: slideIn 0.4s ease;
            z-index: 1000;
        }

        .contextual-prompt.show {
            display: block;
        }

        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .prompt-close {
            position: absolute;
            top: 8px;
            right: 8px;
            cursor: pointer;
            color: var(--text-secondary);
            font-size: 16px;
        }

        .prompt-close:hover {
            color: var(--electric-blue);
        }

        /* Responsive Design */
        @media (max-width: 1024px) {
            .container {
                grid-template-columns: 1fr 1fr;
                grid-template-rows: auto auto auto;
            }

            .left-panel {
                grid-column: 1;
                grid-row: 1;
            }

            .center-panel {
                grid-column: 2;
                grid-row: 1 / 3;
            }

            .right-panel {
                grid-column: 1 / -1;
                grid-row: 2;
            }

            .bottom-panel {
                grid-row: 3;
            }
        }

        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
                grid-template-rows: auto;
                gap: 10px;
                padding: 10px;
            }

            .left-panel,
            .center-panel,
            .right-panel,
            .bottom-panel {
                grid-column: 1;
            }

            .reactor-container {
                width: 150px;
                height: 150px;
            }

            .command-input-wrapper {
                flex: 1;
            }
        }

        /* Hidden input for file upload */
        input[type="file"] {
            display: none;
        }

        .alert-block {
            background: rgba(255, 140, 0, 0.1);
            border-left: 3px solid var(--deep-orange);
            padding: 12px;
            border-radius: 8px;
            margin-top: 10px;
            color: var(--deep-orange);
            font-size: 12px;
            animation: alertPulse 2s ease-in-out infinite;
        }

        @keyframes alertPulse {
            0%, 100% { box-shadow: inset 0 0 10px rgba(255, 140, 0, 0.1); }
            50% { box-shadow: inset 0 0 20px rgba(255, 140, 0, 0.3); }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Left Panel: System Telemetry -->
        <div class="left-panel">
            <h3 style="color: var(--bright-cyan); margin-bottom: 10px;">⚡ SYSTEM TELEMETRY</h3>
            
            <div class="stat-block">
                <div class="stat-label">CPU Load</div>
                <div class="stat-value" id="cpuValue">45%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="cpuBar"></div>
                </div>
                <div style="font-size: 10px; color: var(--text-secondary); margin-top: 5px;">Cores: 8 | Temp: 62°C</div>
            </div>

            <div class="stat-block">
                <div class="stat-label">Memory Usage</div>
                <div class="stat-value" id="ramValue">62%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="ramBar"></div>
                </div>
                <div style="font-size: 10px; color: var(--text-secondary); margin-top: 5px;">16GB | Available: 6.08GB</div>
            </div>

            <div class="stat-block">
                <div class="stat-label">Network Speed</div>
                <div class="stat-value" id="netValue">125 Mbps</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="netBar"></div>
                </div>
                <div style="font-size: 10px; color: var(--text-secondary); margin-top: 5px;">↓125 Mbps | ↑75 Mbps</div>
            </div>

            <div class="stat-block">
                <div class="stat-label">Storage</div>
                <div class="stat-value" id="storageValue">78%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="storageBar"></div>
                </div>
                <div style="font-size: 10px; color: var(--text-secondary); margin-top: 5px;">468GB / 600GB Used</div>
            </div>

            <div class="stat-block" id="batteryBlock">
                <div class="stat-label">Battery</div>
                <div class="stat-value" id="batteryValue">85%</div>
                <div class="progress-bar">
                    <div class="progress-fill" id="batteryBar"></div>
                </div>
                <div style="font-size: 10px; color: var(--text-secondary); margin-top: 5px;">Charging</div>
            </div>
        </div>

        <!-- Center Panel: Arc Reactor -->
        <div class="center-panel">
            <div class="reactor-container">
                <div class="arc-reactor">
                    <div class="reactor-core" id="reactorCore">
                        <div class="equalizer" id="equalizer"></div>
                    </div>
                    <div class="progress-ring" id="progressRing">0%</div>
                </div>
            </div>
            <div style="text-align: center; font-size: 12px; color: var(--text-secondary);">
                <span class="status-indicator"></span>
                <span>JARVIS CORE ONLINE</span>
            </div>
        </div>

        <!-- Right Panel: Intelligence Output -->
        <div class="right-panel" id="outputTerminal">
            <div style="color: var(--bright-cyan); font-size: 12px; margin-bottom: 10px;">📡 INTELLIGENCE STREAM</div>
            <div class="terminal-line">
                <span class="status-indicator"></span>Initializing JARVIS Protocol v2.1...
            </div>
            <div class="terminal-line">
                <span class="status-indicator"></span>Loading AI Models...
            </div>
            <div class="terminal-line">
                <span class="status-indicator"></span>System Ready. Awaiting Commands.
            </div>
        </div>

        <!-- Bottom Panel: Command Center -->
        <div class="bottom-panel">
            <div class="command-input-wrapper">
                <span style="color: var(--electric-blue);">$ </span>
                <input 
                    type="text" 
                    id="commandInput" 
                    placeholder="Ask JARVIS anything..."
                    autocomplete="off"
                >
                <div class="loading-dots" id="loadingDots" style="display: none;">
                    <div class="loading-dot"></div>
                    <div class="loading-dot"></div>
                    <div class="loading-dot"></div>
                </div>
            </div>

            <div class="control-icons">
                <button class="icon-btn" id="micBtn" title="Voice Command">
                    🎤
                </button>
                <button class="icon-btn" id="cameraBtn" title="Camera">
                    📷
                </button>
                <button class="icon-btn" id="uploadBtn" title="Upload Image">
                    📤
                </button>
                <button class="icon-btn" id="submitBtn" title="Submit">
                    ➤
                </button>
            </div>
        </div>
    </div>

    <!-- Hidden file input -->
    <input type="file" id="fileInput" accept="image/*">

    <!-- Contextual Prompt -->
    <div class="contextual-prompt" id="contextualPrompt">
        <span class="prompt-close" onclick="closePrompt()">✕</span>
        <div id="promptText"></div>
    </div>

    <script>
        const API_KEY = 'AIzaSyBuTxvLk00YVmIEQZ1m13DLwM-ZdALoK1Q';
        const GOOGLE_GENERATIVE_AI_URL = 'https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent';

        // Initialize equalizer bars
        function initializeEqualizer() {
            const equalizer = document.getElementById('equalizer');
            const barCount = 32;
            
            for (let i = 0; i < barCount; i++) {
                const bar = document.createElement('div');
                bar.className = 'equalizer-bar';
                const angle = (i / barCount) * 360;
                bar.style.transform = `rotate(${angle}deg) translateY(-90px)`;
                bar.style.animationDelay = `${i * 0.05}s`;
                bar.style.animationDuration = `${0.4 + (i % 3) * 0.2}s`;
                equalizer.appendChild(bar);
            }
        }

        // Initialize system telemetry simulation
        function startTelemetrySimulation() {
            const telemetryData = {
                cpu: { min: 25, max: 85 },
                ram: { min: 50, max: 90 },
                network: { min: 80, max: 150 },
                storage: { min: 70, max: 85 },
                battery: { min: 20, max: 100 }
            };

            function updateTelemetry() {
                Object.keys(telemetryData).forEach(key => {
                    const data = telemetryData[key];
                    const value = Math.floor(Math.random() * (data.max - data.min + 1) + data.min);
                    
                    const valueEl = document.getElementById(`${key}Value`);
                    const barEl = document.getElementById(`${key}Bar`);
                    
                    if (valueEl && barEl) {
                        if (key === 'network') {
                            valueEl.textContent = value + ' Mbps';
                        } else if (key === 'battery') {
                            valueEl.textContent = value + '%';
                        } else {
                            valueEl.textContent = value + '%';
                        }
                        barEl.style.width = Math.min(value, 100) + '%';
                    }
                });
            }

            updateTelemetry();
            setInterval(updateTelemetry, 2000);
        }

        // Type out effect for terminal
        function typeOutLine(text, appendToId = 'outputTerminal') {
            const container = document.getElementById(appendToId);
            const line = document.createElement('div');
            line.className = 'terminal-line';
            container.appendChild(line);

            let charIndex = 0;
            function typeChar() {
                if (charIndex < text.length) {
                    line.textContent += text[charIndex];
                    charIndex++;
                    setTimeout(typeChar, 30);
                } else {
                    container.scrollTop = container.scrollHeight;
                }
            }

            typeChar();
        }

        // Show contextual prompt
        function showContextualPrompt(message) {
            const prompt = document.getElementById('contextualPrompt');
            const promptText = document.getElementById('promptText');
            promptText.innerHTML = message;
            prompt.classList.add('show');
            setTimeout(() => {
                prompt.classList.remove('show');
            }, 5000);
        }

        function closePrompt() {
            document.getElementById('contextualPrompt').classList.remove('show');
        }

        // Activate reactor on user interaction
        function activateReactor() {
            const reactor = document.getElementById('reactorCore');
            reactor.classList.add('active');
            setTimeout(() => {
                reactor.classList.remove('active');
            }, 1000);
        }

        // Show loading animation
        function showLoading() {
            document.getElementById('loadingDots').style.display = 'flex';
            document.getElementById('reactorCore').classList.add('active');
        }

        function hideLoading() {
            document.getElementById('loadingDots').style.display = 'none';
            document.getElementById('reactorCore').classList.remove('active');
        }

        // Progress animation
        function showProgressAnimation(duration = 3000) {
            const ring = document.getElementById('progressRing');
            ring.classList.add('active');
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.random() * 30;
                if (progress > 100) progress = 100;
                ring.textContent = Math.floor(progress) + '%';
                if (progress >= 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        ring.classList.remove('active');
                    }, 500);
                }
            }, 200);
        }

        // Send message to Gemini API
        async function sendToGemini(message) {
            showLoading();
            showProgressAnimation();

            try {
                const response = await fetch(`${GOOGLE_GENERATIVE_AI_URL}?key=${API_KEY}`, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        contents: [{
                            parts: [{
                                text: message
                            }]
                        }]
                    })
                });

                const data = await response.json();

                if (data.candidates && data.candidates[0].content) {
                    const reply = data.candidates[0].content.parts[0].text;
                    typeOutLine(`📨 JARVIS: ${reply}`);
                    
                    // Show contextual follow-up based on command
                    if (message.toLowerCase().includes('memory') || message.toLowerCase().includes('ram')) {
                        showContextualPrompt('💾 Memory usage is at 62%, Sir. Do you want me to terminate background processes?');
                    } else if (message.toLowerCase().includes('cpu')) {
                        showContextualPrompt('⚙️ CPU Load is at 45%, Sir. Would you like me to optimize performance?');
                    } else if (message.toLowerCase().includes('open') || message.toLowerCase().includes('youtube')) {
                        showContextualPrompt('🎬 Initiating application launch sequence. Do you want me to maximize the window?');
                    }
                } else {
                    typeOutLine('⚠️ JARVIS: Unable to process request at this moment.');
                }
            } catch (error) {
                console.error('API Error:', error);
                typeOutLine('❌ JARVIS: Connection error. Please try again.');
            } finally {
                hideLoading();
            }
        }

        // Handle command submission
        document.getElementById('commandInput').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                const command = e.target.value.trim();
                if (command) {
                    activateReactor();
                    typeOutLine(`$ ${command}`);
                    sendToGemini(command);
                    e.target.value = '';
                }
            }
        });

        // Submit button
        document.getElementById('submitBtn').addEventListener('click', () => {
            const command = document.getElementById('commandInput').value.trim();
            if (command) {
                activateReactor();
                typeOutLine(`$ ${command}`);
                sendToGemini(command);
                document.getElementById('commandInput').value = '';
            }
        });

        // Microphone button - Web Speech API
        let recognition;
        let isListening = false;

        if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
            recognition = new SpeechRecognition();
            recognition.continuous = false;
            recognition.interimResults = false;
            recognition.language = 'en-US';

            recognition.onstart = () => {
                isListening = true;
                document.getElementById('micBtn').classList.add('active');
                activateReactor();
            };

            recognition.onresult = (event) => {
                let transcript = '';
                for (let i = event.resultIndex; i < event.results.length; i++) {
                    transcript += event.results[i][0].transcript;
                }
                document.getElementById('commandInput').value = transcript;
                activateReactor();
                typeOutLine(`🎤 [Voice Command]: ${transcript}`);
                sendToGemini(transcript);
            };

            recognition.onend = () => {
                isListening = false;
                document.getElementById('micBtn').classList.remove('active');
            };

            recognition.onerror = (event) => {
                typeOutLine(`❌ Voice Error: ${event.error}`);
            };
        }

        document.getElementById('micBtn').addEventListener('click', () => {
            if (recognition) {
                if (isListening) {
                    recognition.abort();
                } else {
                    recognition.start();
                }
            } else {
                typeOutLine('🔇 Voice recognition not supported in your browser.');
            }
        });

        // Camera button
        document.getElementById('cameraBtn').addEventListener('click', async () => {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' } });
                activateReactor();
                typeOutLine('📷 Camera activated. Capturing frame...');
                
                const video = document.createElement('video');
                video.srcObject = stream;
                video.play();

                setTimeout(() => {
                    const canvas = document.createElement('canvas');
                    canvas.width = video.videoWidth;
                    canvas.height = video.videoHeight;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(video, 0, 0);
                    
                    stream.getTracks().forEach(track => track.stop());
                    
                    canvas.toBlob((blob) => {
                        typeOutLine('✅ Frame captured successfully.');
                        showContextualPrompt('📸 Image captured. Would you like me to analyze this image or save it?');
                    });
                }, 1500);
            } catch (error) {
                typeOutLine('❌ Camera access denied: ' + error.message);
            }
        });

        // Upload button
        document.getElementById('uploadBtn').addEventListener('click', () => {
            document.getElementById('fileInput').click();
        });

        document.getElementById('fileInput').addEventListener('change', (e) => {
            if (e.target.files.length > 0) {
                const file = e.target.files[0];
                activateReactor();
                typeOutLine(`📤 File uploaded: ${file.name} (${(file.size / 1024).toFixed(2)} KB)`);
                showContextualPrompt(`🖼️ File received: ${file.name}. Would you like me to analyze this image?`);
            }
        });

        // Mouse parallax effect
        document.addEventListener('mousemove', (e) => {
            const reactor = document.querySelector('.reactor-container');
            const x = (window.innerWidth / 2 - e.clientX) / 50;
            const y = (window.innerHeight / 2 - e.clientY) / 50;
            
            reactor.style.transform = `translateX(${x}px) translateY(${y}px)`;
        });

        // Left panel stat block interaction
        document.querySelectorAll('.stat-block').forEach((block, index) => {
            block.addEventListener('click', () => {
                activateReactor();
                const labels = ['CPU', 'Memory', 'Network', 'Storage', 'Battery'];
                const label = labels[index];
                const value = block.querySelector('.stat-value').textContent;
                
                if (index === 1) { // RAM
                    showContextualPrompt(`💾 ${label} usage is at ${value}. Do you want me to clear cache and optimize memory?`);
                } else if (index === 0) { // CPU
                    showContextualPrompt(`⚙️ ${label} Load is at ${value}. Would you like me to manage running processes?`);
                } else {
                    showContextualPrompt(`📊 Current ${label} status: ${value}`);
                }
            });
        });

        // Right panel interaction
        document.getElementById('outputTerminal').addEventListener('click', () => {
            document.getElementById('commandInput').focus();
        });

        // Initialize on load
        window.addEventListener('load', () => {
            initializeEqualizer();
            startTelemetrySimulation();
            typeOutLine('🚀 JARVIS Mobile Dashboard v2.1 Initialized');
            typeOutLine('🔐 All systems operational and ready for commands');
        });

        // Add some example commands
        const exampleCommands = [
            'How is my system health?',
            'Open YouTube for me',
            'Tell me a joke',
            'What are my network stats?',
            'Show me the weather'
        ];

        // Keyboard shortcut for quick commands
        document.addEventListener('keydown', (e) => {
            if (e.ctrlKey && e.key === 'j') {
                document.getElementById('commandInput').focus();
            }
        });
    </script>
</body>
</html>
