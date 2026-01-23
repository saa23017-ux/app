<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>弓道的中管理「雷鳴」</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* Base styles */
        :root {
            --kyudo-black: #1c1917;
            --kyudo-white: #ffffff;
            --kyudo-target-blue: #000000;
        }

        body, html {
            height: 100%;
            margin: 0;
            padding: 0;
            background-color: #f5f5f4;
            color: var(--kyudo-black);
            font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', Meiryo, sans-serif;
            overflow-x: hidden;
        }

        /* Target graphic with traditional circles */
        .target-graphic {
            background: radial-gradient(circle, 
                #fff 0%, #fff 14%, 
                #000 14%, #000 28%, 
                #fff 28%, #fff 42%, 
                #000 42%, #000 56%, 
                #fff 56%, #fff 70%, 
                #000 70%, #000 100%
            );
            aspect-ratio: 1 / 1;
            border-radius: 50%;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.2);
            position: relative;
            cursor: crosshair;
            touch-action: none;
            border: 6px solid rgba(255,255,255,0.5);
        }

        /* Hit markers */
        .hit-marker {
            position: absolute;
            transform: translate(-50%, -50%);
            width: 20px;
            height: 20px;
            border-radius: 50%;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.3);
            z-index: 30;
            pointer-events: none;
        }

        .hit-success { background-color: #10b981; }
        .hit-fail { background-color: #ef4444; }

        /* Smooth slide-up for AI panel */
        .ai-panel {
            transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            transform: translateY(100%);
        }
        .ai-panel.active {
            transform: translateY(0);
        }

        /* Utility classes */
        .hide-scrollbar::-webkit-scrollbar { display: none; }
        .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        /* Ensure main content is scrollable */
        main {
            min-height: calc(100vh - 64px);
        }
    </style>
</head>
<body class="flex flex-col">

    <!-- Global Header -->
    <header class="sticky top-0 bg-white/90 backdrop-blur-md border-b z-40 px-4 py-3 flex items-center justify-between shadow-sm">
        <div class="flex items-center gap-2">
            <div class="bg-stone-900 p-1.5 rounded-lg text-white">
                <i data-lucide="target" class="w-4 h-4"></i>
            </div>
            <h1 class="text-xl font-black tracking-tighter italic">RAIMEI</h1>
        </div>
        <nav class="flex bg-stone-100 p-1 rounded-full border border-stone-200">
            <button id="nav-record" onclick="showView('record')" class="px-5 py-1.5 text-xs font-bold rounded-full transition-all bg-white shadow-sm text-black">記録</button>
            <button id="nav-history" onclick="showView('history')" class="px-5 py-1.5 text-xs font-bold rounded-full transition-all text-stone-400">履歴</button>
        </nav>
    </header>

    <!-- Main Content Area (Scrollable) -->
    <main id="content-container" class="flex-1 overflow-y-auto overflow-x-hidden pb-24">
        
        <!-- Record View -->
        <section id="view-record" class="animate-in fade-in duration-300">
            <!-- Target Display Section -->
            <div class="w-full bg-stone-200 border-b border-stone-300 py-12 flex flex-col items-center justify-center relative px-4">
                <div id="target-ui" class="target-graphic w-full max-w-[340px] relative">
                    <div id="markers-layer" class="absolute inset-0 overflow-hidden rounded-full"></div>
                </div>
                
                <div class="mt-8 flex gap-4 items-center">
                    <div class="bg-white/80 backdrop-blur-sm px-4 py-2 rounded-full text-[11px] font-bold text-stone-600 shadow-sm border border-stone-200 flex items-center gap-2">
                        <i data-lucide="crosshair" class="w-3.5 h-3.5"></i> タップして矢所を記録
                    </div>
                    <button onclick="undoLastHit()" class="bg-white p-2 rounded-full shadow-sm border border-stone-200 text-stone-400 active:scale-90 transition-all">
                        <i data-lucide="undo-2" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>

            <!-- Input and Stats Section -->
            <div class="p-6 space-y-6 max-w-md mx-auto">
                <div class="grid grid-cols-2 gap-4">
                    <div class="bg-white p-4 rounded-2xl shadow-sm border border-stone-200">
                        <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-1">現在の的中</p>
                        <p class="text-2xl font-black text-stone-900"><span id="stat-hits">0</span> <span class="text-sm font-normal text-stone-400">/ <span id="stat-total">0</span></span></p>
                    </div>
                    <div class="bg-white p-4 rounded-2xl shadow-sm border border-stone-200">
                        <p class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-1">的中率</p>
                        <p class="text-2xl font-black text-emerald-500"><span id="stat-rate">0</span><span class="text-sm font-normal text-stone-400">%</span></p>
                    </div>
                </div>

                <div class="space-y-4">
                    <div class="space-y-2">
                        <label class="text-[10px] font-bold uppercase text-stone-400 ml-1">練習ノート / 名前</label>
                        <div class="flex items-center gap-2 bg-white border border-stone-200 rounded-2xl px-4 py-4 focus-within:ring-2 ring-stone-900/10 transition-all">
                            <i data-lucide="pen-line" class="w-4 h-4 text-stone-300"></i>
                            <input id="session-note" type="text" placeholder="例：立順練習、〇〇大会" class="bg-transparent text-sm w-full outline-none font-medium">
                        </div>
                    </div>

                    <button onclick="saveCurrentSession()" class="w-full bg-stone-900 text-white font-bold rounded-2xl h-16 shadow-xl active:scale-95 transition-all flex items-center justify-center gap-3 group">
                        保存して履歴に追加
                        <i data-lucide="arrow-right" class="w-5 h-5 group-hover:translate-x-1 transition-transform"></i>
                    </button>
                    
                    <button onclick="resetCurrentSession()" class="w-full text-stone-400 text-xs font-bold py-2 hover:text-rose-500 transition-colors">
                        記録をリセット
                    </button>
                </div>
            </div>
        </section>

        <!-- History View -->
        <section id="view-history" class="hidden p-6 max-w-md mx-auto space-y-4">
            <div class="flex items-center justify-between mb-2">
                <h2 class="text-xs font-black uppercase text-stone-400 tracking-widest">これまでの稽古</h2>
                <span id="history-count" class="bg-stone-200 text-stone-600 text-[9px] px-2 py-0.5 rounded-full font-bold">0件</span>
            </div>
            <div id="history-list" class="space-y-4">
                <!-- Records will be injected here -->
                <div class="text-center py-20 text-stone-300 flex flex-col items-center">
                    <i data-lucide="layers" class="w-12 h-12 mb-4 opacity-20"></i>
                    <p class="text-sm font-bold opacity-50">記録がまだありません</p>
                </div>
            </div>
        </section>
    </main>

    <!-- AI Floating Action Button -->
    <button id="ai-fab" onclick="toggleAI(true)" class="fixed bottom-8 right-6 z-40 bg-stone-900 text-white w-14 h-14 rounded-full shadow-2xl flex items-center justify-center active:scale-90 transition-all hover:bg-stone-800 border-2 border-white/20">
        <i data-lucide="sparkles" class="w-6 h-6"></i>
    </button>

    <!-- AI Chat Overlay -->
    <div id="ai-overlay" class="fixed inset-0 z-50 bg-stone-900/40 backdrop-blur-sm hidden flex items-end sm:items-center sm:justify-center" onclick="toggleAI(false)">
        <div id="ai-panel" class="ai-panel bg-white w-full sm:w-[450px] h-[80vh] sm:h-[600px] rounded-t-[2.5rem] sm:rounded-3xl flex flex-col shadow-2xl" onclick="event.stopPropagation()">
            <!-- Handle for mobile -->
            <div class="h-1.5 w-12 bg-stone-200 rounded-full mx-auto mt-4 mb-2 sm:hidden"></div>
            
            <!-- Chat Header -->
            <div class="px-6 py-4 flex justify-between items-center border-b border-stone-100">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-stone-900 rounded-xl flex items-center justify-center text-white">
                        <i data-lucide="bot" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="text-sm font-black text-stone-800">弓道AI相談員</h3>
                        <p class="text-[9px] text-emerald-500 font-bold uppercase">Sensei AI</p>
                    </div>
                </div>
                <button onclick="toggleAI(false)" class="bg-stone-100 p-2 rounded-full text-stone-400 hover:text-stone-900 transition-colors">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>
            
            <!-- Chat Messages Area -->
            <div id="chat-box" class="flex-1 overflow-y-auto p-6 space-y-6 bg-stone-50/50 hide-scrollbar">
                <div class="flex flex-col items-start">
                    <div class="max-w-[85%] px-5 py-3 rounded-2xl text-[13px] bg-white border border-stone-200 text-stone-700 rounded-tl-none shadow-sm leading-relaxed">
                        こんにちは。本日の稽古、お疲れ様です。<br>射癖の悩みや、道具の扱い、礼法など、何でも聞いてください。
                    </div>
                </div>
            </div>

            <!-- Chat Input -->
            <div class="p-6 bg-white border-t border-stone-100 pb-10 sm:pb-6">
                <div class="flex gap-2 bg-stone-100 p-1.5 rounded-full border border-stone-200 focus-within:bg-white focus-within:border-stone-900/20 transition-all">
                    <input id="chat-input" type="text" placeholder="「早気の直し方は？」など..." class="flex-1 bg-transparent px-4 py-2 text-xs outline-none">
                    <button onclick="sendChat()" class="bg-stone-900 text-white w-10 h-10 rounded-full flex items-center justify-center active:scale-90 shadow-md">
                        <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- State Management ---
        const apiKey = ""; // Runtime provided
        let currentHits = [];
        let savedHistory = [];
        let activeTab = 'record';

        // --- Initialization ---
        window.onload = () => {
            lucide.createIcons();
            loadHistoryFromLocal(); // 簡易的な永続化
            updateStats();
        };

        // --- View Navigation ---
        function showView(view) {
            activeTab = view;
            const isRecord = view === 'record';
            document.getElementById('view-record').classList.toggle('hidden', !isRecord);
            document.getElementById('view-history').classList.toggle('hidden', isRecord);
            
            // Update Tab UI
            document.getElementById('nav-record').className = isRecord 
                ? 'px-5 py-1.5 text-xs font-bold rounded-full transition-all bg-white shadow-sm text-black' 
                : 'px-5 py-1.5 text-xs font-bold rounded-full transition-all text-stone-400';
            
            document.getElementById('nav-history').className = !isRecord 
                ? 'px-5 py-1.5 text-xs font-bold rounded-full transition-all bg-white shadow-sm text-black' 
                : 'px-5 py-1.5 text-xs font-bold rounded-full transition-all text-stone-400';

            if (!isRecord) renderHistory();
            
            // Reset scroll position on switch
            document.getElementById('content-container').scrollTop = 0;
        }

        // --- Recording Logic ---
        const targetUi = document.getElementById('target-ui');
        targetUi.addEventListener('click', (e) => {
            const rect = targetUi.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            
            // Calculate distance from center to determine hit
            const centerX = rect.width / 2;
            const centerY = rect.height / 2;
            const distance = Math.sqrt(Math.pow(x - centerX, 2) + Math.pow(y - centerY, 2));
            const isHit = distance <= (rect.width / 2);

            // Save as percentages for responsiveness
            const xPct = (x / rect.width) * 100;
            const yPct = (y / rect.height) * 100;

            currentHits.push({ xPct, yPct, isHit });
            addMarker(xPct, yPct, isHit);
            updateStats();
        });

        function addMarker(x, y, isHit) {
            const marker = document.createElement('div');
            marker.className = `hit-marker ${isHit ? 'hit-success' : 'hit-fail'} animate-in zoom-in duration-300`;
            marker.style.left = `${x}%`;
            marker.style.top = `${y}%`;
            document.getElementById('markers-layer').appendChild(marker);
        }

        function undoLastHit() {
            if (currentHits.length === 0) return;
            currentHits.pop();
            const markers = document.getElementById('markers-layer');
            if (markers.lastChild) markers.removeChild(markers.lastChild);
            updateStats();
        }

        function updateStats() {
            const total = currentHits.length;
            const hits = currentHits.filter(h => h.isHit).length;
            const rate = total === 0 ? 0 : Math.round((hits / total) * 100);

            document.getElementById('stat-total').innerText = total;
            document.getElementById('stat-hits').innerText = hits;
            document.getElementById('stat-rate').innerText = rate;
        }

        function resetCurrentSession() {
            currentHits = [];
            document.getElementById('markers-layer').innerHTML = '';
            document.getElementById('session-note').value = '';
            updateStats();
        }

        // --- History Logic ---
        function saveCurrentSession() {
            if (currentHits.length === 0) return;

            const note = document.getElementById('session-note').value || "無題の稽古";
            const session = {
                id: Date.now(),
                note: note,
                total: currentHits.length,
                hits: currentHits.filter(h => h.isHit).length,
                rate: Math.round((currentHits.filter(h => h.isHit).length / currentHits.length) * 100),
                date: new Date().toLocaleDateString('ja-JP', { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' }),
                markers: [...currentHits]
            };

            savedHistory.unshift(session);
            saveHistoryToLocal();
            resetCurrentSession();
            showView('history');
        }

        function renderHistory() {
            const container = document.getElementById('history-list');
            document.getElementById('history-count').innerText = `${savedHistory.length}件`;

            if (savedHistory.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-20 text-stone-300 flex flex-col items-center">
                        <i data-lucide="layers" class="w-12 h-12 mb-4 opacity-20"></i>
                        <p class="text-sm font-bold opacity-50">記録がまだありません</p>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            container.innerHTML = savedHistory.map(item => `
                <div class="bg-white rounded-3xl p-5 border border-stone-200 shadow-sm flex items-center justify-between group animate-in slide-in-from-bottom-4 duration-500">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-2xl bg-stone-100 flex flex-col items-center justify-center border border-stone-200">
                            <span class="text-[14px] font-black text-stone-800">${item.rate}%</span>
                            <span class="text-[8px] font-bold text-stone-400 uppercase">Hit</span>
                        </div>
                        <div>
                            <h4 class="text-sm font-black text-stone-800 mb-0.5">${item.note}</h4>
                            <div class="flex items-center gap-2 text-[10px] text-stone-400 font-bold uppercase tracking-tight">
                                <span>${item.date}</span>
                                <span class="text-stone-200">|</span>
                                <span class="text-emerald-500">${item.hits} 的中 / ${item.total} 射</span>
                            </div>
                        </div>
                    </div>
                    <button onclick="deleteHistory(${item.id})" class="opacity-0 group-hover:opacity-100 text-stone-300 hover:text-rose-500 transition-all p-2">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                    </button>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function deleteHistory(id) {
            savedHistory = savedHistory.filter(item => item.id !== id);
            saveHistoryToLocal();
            renderHistory();
        }

        // Local Storage simple sync
        function saveHistoryToLocal() {
            localStorage.setItem('raimei_history', JSON.stringify(savedHistory));
        }
        function loadHistoryFromLocal() {
            const raw = localStorage.getItem('raimei_history');
            if (raw) savedHistory = JSON.parse(raw);
        }

        // --- AI Chat Logic ---
        function toggleAI(show) {
            const overlay = document.getElementById('ai-overlay');
            const panel = document.getElementById('ai-panel');
            if (show) {
                overlay.classList.remove('hidden');
                setTimeout(() => panel.classList.add('active'), 10);
            } else {
                panel.classList.remove('active');
                setTimeout(() => overlay.classList.add('hidden'), 400);
            }
        }

        async function sendChat() {
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if (!text) return;

            addChatMessage(text, 'user');
            input.value = '';

            // Show Thinking
            const thinkingId = 'think-' + Date.now();
            const thinkingEl = document.createElement('div');
            thinkingEl.id = thinkingId;
            thinkingEl.className = 'flex items-center gap-2 px-2';
            thinkingEl.innerHTML = `<div class="w-1 h-1 bg-stone-300 rounded-full animate-bounce"></div><div class="w-1 h-1 bg-stone-300 rounded-full animate-bounce" style="animation-delay: 0.2s"></div><div class="w-1 h-1 bg-stone-300 rounded-full animate-bounce" style="animation-delay: 0.4s"></div>`;
            document.getElementById('chat-box').appendChild(thinkingEl);
            scrollToBottom();

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text }] }],
                        systemInstruction: { 
                            parts: [{ text: "あなたは弓道の熟練指導者です。ユーザーの技術的な悩みや弓道に関する質問に対し、専門用語（会、離れ、残身、手の内など）を適切に交えながら、温かく、かつ厳しい武道家としての視点でアドバイスしてください。回答は簡潔に、箇条書きなども使って読みやすくしてください。" }] 
                        }
                    })
                });
                
                const data = await response.json();
                document.getElementById(thinkingId).remove();
                
                if (data.candidates?.[0]?.content?.parts?.[0]?.text) {
                    addChatMessage(data.candidates[0].content.parts[0].text, 'ai');
                } else {
                    addChatMessage("申し訳ございません。今は少し集中が切れてしまったようです（エラーが発生しました）。", 'ai');
                }
            } catch (err) {
                if (document.getElementById(thinkingId)) document.getElementById(thinkingId).remove();
                addChatMessage("道場の外との通信が途切れたようです。時間を置いてまたお越しください。", 'ai');
            }
        }

        function addChatMessage(text, role) {
            const box = document.getElementById('chat-box');
            const wrap = document.createElement('div');
            wrap.className = `flex flex-col ${role === 'user' ? 'items-end' : 'items-start'} animate-in slide-in-from-bottom-2 duration-300`;
            
            const msg = document.createElement('div');
            msg.className = `max-w-[85%] px-5 py-3 rounded-2xl text-[13px] leading-relaxed shadow-sm ${
                role === 'user' ? 'bg-stone-900 text-white rounded-tr-none' : 'bg-white border border-stone-200 text-stone-700 rounded-tl-none'
            }`;
            msg.innerText = text;
            
            wrap.appendChild(msg);
            box.appendChild(wrap);
            scrollToBottom();
        }

        function scrollToBottom() {
            const box = document.getElementById('chat-box');
            box.scrollTo({ top: box.scrollHeight, behavior: 'smooth' });
        }

        document.getElementById('chat-input').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') sendChat();
        });
    </script>
</body>
</html>
