import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInWithCustomToken, 
  signInAnonymously, 
  onAuthStateChanged
} from 'firebase/auth';
import { 
  getFirestore, 
  collection, 
  onSnapshot, 
  addDoc, 
  doc,
  deleteDoc,
  serverTimestamp
} from 'firebase/firestore';
import { 
  Target, 
  Trash2, 
  RefreshCw, 
  X, 
  Send,
  History,
  HelpCircle,
  User,
  MessageSquare,
  Sparkles
} from 'lucide-react';

const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'kyudo-pro-tracker-v12';
const apiKey = ""; 

const App = () => {
  const [user, setUser] = useState(null);
  const [activeTab, setActiveTab] = useState('target');
  const [hits, setHits] = useState([]); 
  const [userName, setUserName] = useState("");
  const [records, setRecords] = useState([]);
  const [isSaving, setIsSaving] = useState(false);
  
  const [isChatOpen, setIsChatOpen] = useState(false);
  const [chatInput, setChatInput] = useState("");
  const [chatMessages, setChatMessages] = useState([
    { role: 'ai', text: '弓道AIコーチです。射癖の悩みや、射法八節のコツなど、何でも聞いてください。' }
  ]);
  const [isAiTyping, setIsAiTyping] = useState(false);
  
  const targetGraphicRef = useRef(null);
  const chatEndRef = useRef(null);

  useEffect(() => {
    if (chatEndRef.current && isChatOpen) {
      chatEndRef.current.scrollIntoView({ behavior: 'smooth' });
    }
  }, [chatMessages, isChatOpen]);

  useEffect(() => {
    const initAuth = async () => {
      if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
        await signInWithCustomToken(auth, __initial_auth_token);
      } else {
        await signInAnonymously(auth);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user) return;
    const q = collection(db, 'artifacts', appId, 'users', user.uid, 'sessions');
    const unsubscribe = onSnapshot(q, (snapshot) => {
      const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setRecords(data.sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0)));
    }, (err) => console.error(err));
    return () => unsubscribe();
  }, [user]);

  const askAi = async () => {
    if (!chatInput.trim() || isAiTyping) return;
    const userMsg = chatInput;
    setChatMessages(prev => [...prev, { role: 'user', text: userMsg }]);
    setChatInput("");
    setIsAiTyping(true);

    try {
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: userMsg }] }],
          systemInstruction: { 
            parts: [{ text: "あなたは熟練の弓道指導者です。ユーザーの技術的な悩み（射癖、射法八節など）に対し、簡潔で分かりやすいアドバイスを3行程度で回答してください。精神論よりも具体的な体の動かし方に重点を置いてください。" }] 
          }
        })
      });
      
      const data = await response.json();
      const aiResponseText = data.candidates?.[0]?.content?.parts?.[0]?.text || "アドバイスを生成できませんでした。";
      
      setChatMessages(prev => [...prev, { role: 'ai', text: aiResponseText.trim() }]);
    } catch (error) {
      setChatMessages(prev => [...prev, { role: 'ai', text: "通信エラーが発生しました。時間を置いて再度お試しください。" }]);
    } finally {
      setIsAiTyping(false);
    }
  };

  const handleAreaClick = (e) => {
    if (!targetGraphicRef.current || isChatOpen) return;
    const rect = targetGraphicRef.current.getBoundingClientRect();
    const centerX = rect.left + rect.width / 2;
    const centerY = rect.top + rect.height / 2;
    const distance = Math.sqrt(Math.pow(e.clientX - centerX, 2) + Math.pow(e.clientY - centerY, 2));
    const targetRadius = rect.width / 2;
    const isHit = distance <= targetRadius;
    const container = e.currentTarget.getBoundingClientRect();
    const x = ((e.clientX - container.left) / container.width) * 100;
    const y = ((e.clientY - container.top) / container.height) * 100;
    setHits(prev => [...prev, { x, y, isHit, id: Date.now() }]);
  };

  const saveSession = async () => {
    if (!user || hits.length === 0) return;
    setIsSaving(true);
    try {
      const hitCount = hits.filter(h => h.isHit).length;
      await addDoc(collection(db, 'artifacts', appId, 'users', user.uid, 'sessions'), {
        userName: userName || "無記名",
        hits,
        total: hits.length,
        hitCount,
        accuracy: Math.round((hitCount / hits.length) * 100),
        timestamp: serverTimestamp()
      });
      setHits([]);
      setUserName("");
      setActiveTab('history');
    } catch (err) { console.error(err); } finally { setIsSaving(false); }
  };

  return (
    <div className="flex flex-col h-screen bg-stone-100 text-stone-900 overflow-hidden select-none font-sans">
      <header className="bg-white border-b px-4 py-3 flex items-center justify-between shadow-sm z-30">
        <div className="flex items-center gap-2">
          <div className="bg-stone-900 p-1.5 rounded-lg text-white">
            <Target size={18} />
          </div>
          <h1 className="text-lg font-black tracking-tighter uppercase">Raimei</h1>
        </div>
        <nav className="flex bg-stone-100 p-1 rounded-full border border-stone-200">
          <button onClick={() => setActiveTab('target')} className={`px-4 py-1.5 text-[10px] font-bold rounded-full transition-all ${activeTab === 'target' ? 'bg-white shadow-sm text-black' : 'text-stone-400'}`}>的中管理</button>
          <button onClick={() => setActiveTab('history')} className={`px-4 py-1.5 text-[10px] font-bold rounded-full transition-all ${activeTab === 'history' ? 'bg-white shadow-sm text-black' : 'text-stone-400'}`}>練習履歴</button>
        </nav>
      </header>

      <main className="flex-1 relative overflow-hidden flex flex-col">
        {activeTab === 'target' ? (
          <>
            <div className="flex-1 bg-stone-200 relative flex items-center justify-center cursor-crosshair touch-none overflow-hidden" onClick={handleAreaClick}>
              <div 
                ref={targetGraphicRef}
                className="relative w-[300px] h-[300px] sm:w-[450px] sm:h-[450px] rounded-full shadow-2xl z-10 border-[10px] border-white/40"
                style={{ background: `radial-gradient(circle, #fff 0%, #fff 14%, #000 14%, #000 28%, #fff 28%, #fff 42%, #000 42%, #000 56%, #fff 56%, #fff 70%, #000 70%, #000 100%)` }}
              />
              {hits.map((hit) => (
                <div key={hit.id} className="absolute pointer-events-none z-20" style={{ left: `${hit.x}%`, top: `${hit.y}%`, transform: 'translate(-50%, -50%)' }}>
                  {hit.isHit ? (
                    <div className="w-8 h-8 bg-emerald-500 rounded-full border-4 border-white shadow-xl animate-bounce" />
                  ) : (
                    <div className="text-rose-600 drop-shadow-lg scale-150"><X size={28} strokeWidth={4} /></div>
                  )}
                </div>
              ))}
              {hits.length === 0 && (
                <div className="absolute top-8 bg-white/90 backdrop-blur-sm px-4 py-2 rounded-full text-[10px] font-bold text-stone-600 flex items-center gap-2 shadow-sm border border-stone-200">
                  <HelpCircle size={14} /> 的をタップして記録
                </div>
              )}
            </div>

            <div className="bg-white p-4 border-t space-y-3 shadow-[0_-4px_10px_rgba(0,0,0,0.05)] z-20">
              <div className="flex items-center gap-2 bg-stone-50 border rounded-xl px-3 py-2 focus-within:border-stone-400 transition-colors">
                <User size={16} className="text-stone-400" />
                <input 
                  type="text" 
                  value={userName}
                  onChange={(e) => setUserName(e.target.value)}
                  placeholder="射手名を入力"
                  className="bg-transparent text-sm w-full outline-none"
                />
              </div>
              <div className="flex gap-3">
                <button onClick={() => setHits([])} className="bg-stone-100 p-4 rounded-xl text-stone-400 active:bg-stone-200"><RefreshCw size={20} /></button>
                <button 
                  onClick={saveSession} 
                  disabled={hits.length === 0 || isSaving} 
                  className="flex-1 bg-stone-900 text-white font-black rounded-xl disabled:opacity-30 h-14 shadow-md active:scale-95 transition-transform uppercase tracking-widest text-sm"
                >
                  {isSaving ? "SAVING..." : "記録を保存"}
                </button>
              </div>
            </div>
          </>
        ) : (
          <div className="h-full overflow-y-auto p-4 space-y-3 bg-stone-50">
            {records.length === 0 ? (
              <div className="h-full flex flex-col items-center justify-center text-stone-300 gap-4 mt-20">
                <History size={48} strokeWidth={1} />
                <p className="text-sm font-bold">履歴がありません</p>
              </div>
            ) : records.map((rec) => (
              <div key={rec.id} className="bg-white rounded-2xl p-4 border border-stone-200 flex items-center justify-between shadow-sm">
                <div className="flex items-center gap-4">
                  <div className={`w-12 h-12 rounded-xl flex items-center justify-center text-white font-black text-sm ${rec.accuracy >= 50 ? 'bg-emerald-500' : 'bg-stone-800'}`}>{rec.accuracy}%</div>
                  <div>
                    <div className="text-[10px] text-stone-400 font-bold">
                      {rec.timestamp ? new Date(rec.timestamp.seconds * 1000).toLocaleString('ja-JP', {month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit'}) : '---'}
                    </div>
                    <div className="text-sm font-black text-stone-800 mb-0.5">{rec.userName || "無記名"}</div>
                    <div className="text-xs font-bold text-stone-500">{rec.hitCount} <span className="text-[9px] font-normal text-stone-400">/ {rec.total} 射</span></div>
                  </div>
                </div>
                <button onClick={() => deleteDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'sessions', rec.id))} className="text-stone-200 hover:text-rose-500 p-2"><Trash2 size={18} /></button>
              </div>
            ))}
          </div>
        )}
      </main>

      {/* AI Advice Drawer */}
      {isChatOpen && (
        <div 
          className="fixed inset-0 z-[100] bg-stone-900/20 backdrop-blur-sm flex items-end sm:items-end sm:justify-end sm:p-6"
          onClick={() => setIsChatOpen(false)}
        >
          <div 
            className="bg-white/95 backdrop-blur-md w-full sm:w-[360px] h-[70vh] sm:h-[500px] rounded-t-3xl sm:rounded-2xl flex flex-col shadow-2xl border border-white/20 animate-in slide-in-from-bottom duration-200 sm:zoom-in-95"
            onClick={(e) => e.stopPropagation()}
          >
            <div className="px-4 py-3 flex justify-between items-center border-b border-stone-100">
              <div className="flex items-center gap-2">
                <div className="w-8 h-8 bg-stone-900 rounded-lg flex items-center justify-center text-white">
                  <Sparkles size={16} />
                </div>
                <div>
                  <h3 className="text-xs font-black text-stone-800 leading-none">AI弓道相談</h3>
                  <span className="text-[9px] text-stone-400 font-bold uppercase tracking-wider">Advisor</span>
                </div>
              </div>
              <button onClick={() => setIsChatOpen(false)} className="text-stone-400 p-2 hover:bg-stone-100 rounded-full transition-colors">
                <X size={18} />
              </button>
            </div>
            
            <div className="flex-1 overflow-y-auto p-4 space-y-4">
              {chatMessages.map((msg, i) => (
                <div key={i} className={`flex flex-col ${msg.role === 'user' ? 'items-end' : 'items-start'}`}>
                  <div className={`max-w-[90%] px-4 py-3 rounded-2xl text-[12px] leading-relaxed shadow-sm ${
                    msg.role === 'user' ? 'bg-stone-900 text-white rounded-tr-none' : 'bg-stone-100 text-stone-800 rounded-tl-none border border-stone-200'
                  }`}>
                    {msg.text}
                  </div>
                </div>
              ))}
              {isAiTyping && (
                <div className="flex gap-1 ml-1 items-center">
                  <div className="w-6 h-6 bg-stone-100 rounded-full flex items-center justify-center">
                    <RefreshCw size={10} className="animate-spin text-stone-400" />
                  </div>
                  <span className="text-[10px] text-stone-400 font-bold">思考中...</span>
                </div>
              )}
              <div ref={chatEndRef} />
            </div>

            <div className="p-3 bg-white border-t border-stone-100 flex gap-2">
              <input 
                value={chatInput}
                onChange={(e) => setChatInput(e.target.value)}
                onKeyDown={(e) => {
                  if (e.key === 'Enter' && !e.nativeEvent.isComposing) {
                    e.preventDefault();
                    askAi();
                  }
                }}
                placeholder="例: 早気の直し方、手の内のコツなど"
                className="flex-1 bg-stone-50 px-4 py-2.5 rounded-full text-xs outline-none border border-stone-200 focus:border-stone-900 transition-all"
              />
              <button 
                onClick={askAi} 
                disabled={isAiTyping || !chatInput.trim()} 
                className="bg-stone-900 text-white w-9 h-9 rounded-full flex items-center justify-center active:scale-90 disabled:opacity-20 transition-all shadow-lg"
              >
                <Send size={14} />
              </button>
            </div>
          </div>
        </div>
      )}

      {!isChatOpen && (activeTab === 'target') && (
        <button 
          onClick={() => setIsChatOpen(true)}
          className="fixed bottom-32 right-6 z-40 bg-white text-stone-900 w-14 h-14 rounded-full shadow-2xl flex items-center justify-center border border-stone-200 active:scale-90 transition-all group"
        >
          <div className="relative">
            <MessageSquare size={22} />
            <span className="absolute -top-1 -right-1 w-3 h-3 bg-stone-900 rounded-full border-2 border-white"></span>
          </div>
        </button>
      )}
    </div>
  );
};

export default App;
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>弓道的中管理「雷鳴」</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            background-color: #f5f5f4;
            font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', Meiryo, sans-serif;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }
        .target-bg {
            background: radial-gradient(circle, #fff 0%, #fff 14%, #000 14%, #000 28%, #fff 28%, #fff 42%, #000 42%, #000 56%, #fff 56%, #fff 70%, #000 70%, #000 100%);
            aspect-ratio: 1 / 1;
            touch-action: none;
        }
        .chat-container {
            transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            transform: translateY(100%);
        }
        .chat-container.active {
            transform: translateY(0);
        }
        /* スクロールバーの非表示（美観のため） */
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-stone-50">

    <!-- Header (固定) -->
    <header class="sticky top-0 bg-white/80 backdrop-blur-md border-b px-4 py-3 flex items-center justify-between shadow-sm z-50">
        <div class="flex items-center gap-2">
            <div class="bg-stone-900 p-1.5 rounded-lg text-white">
                <i data-lucide="target" class="w-4 h-4"></i>
            </div>
            <h1 class="text-lg font-black tracking-tighter uppercase">Raimei</h1>
        </div>
        <nav class="flex bg-stone-100 p-1 rounded-full border border-stone-200">
            <button id="tab-target-btn" onclick="switchTab('target')" class="px-4 py-1.5 text-[10px] font-bold rounded-full transition-all bg-white shadow-sm text-black">的中記録</button>
            <button id="tab-history-btn" onclick="switchTab('history')" class="px-4 py-1.5 text-[10px] font-bold rounded-full transition-all text-stone-400">履歴</button>
        </nav>
    </header>

    <!-- Main Content (スクロール可能) -->
    <main id="main-content" class="flex-1 overflow-y-auto no-scrollbar pb-32">
        
        <!-- Target View -->
        <div id="view-target" class="w-full flex flex-col items-center">
            <!-- 的の表示エリア -->
            <div id="target-area-container" class="w-full bg-stone-200 py-10 flex flex-col items-center justify-center relative border-b border-stone-300">
                <div id="target-graphic" class="target-bg relative w-[80vw] max-w-[400px] rounded-full shadow-2xl z-10 border-[8px] border-white/40 cursor-crosshair">
                    <div id="hits-container" class="absolute inset-0 pointer-events-none z-20"></div>
                </div>
                
                <div class="mt-6 bg-white/90 backdrop-blur-sm px-4 py-2 rounded-full text-[10px] font-bold text-stone-600 flex items-center gap-2 shadow-sm border border-stone-200">
                    <i data-lucide="info" class="w-3.5 h-3.5"></i> 的をタップして矢所を記録
                </div>
            </div>

            <!-- 操作パネル -->
            <div class="w-full max-w-md p-6 space-y-4">
                <div class="space-y-2">
                    <label class="text-[10px] font-bold uppercase text-stone-400 ml-1">射手情報</label>
                    <div class="flex items-center gap-2 bg-white border rounded-xl px-4 py-3 focus-within:ring-2 ring-stone-900/5 transition-all">
                        <i data-lucide="user" class="w-4 h-4 text-stone-400"></i>
                        <input id="user-name" type="text" placeholder="名前を入力（例：審査練習）" class="bg-transparent text-sm w-full outline-none">
                    </div>
                </div>

                <div class="flex gap-3">
                    <button onclick="clearHits()" class="bg-white border border-stone-200 p-4 rounded-xl text-stone-400 hover:text-stone-600 active:bg-stone-50 transition-colors">
                        <i data-lucide="rotate-ccw" class="w-5 h-5"></i>
                    </button>
                    <button onclick="saveSession()" class="flex-1 bg-stone-900 text-white font-black rounded-xl h-14 shadow-lg active:scale-95 transition-all uppercase tracking-widest text-sm flex items-center justify-center gap-2">
                        記録を保存 <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- 簡易説明 -->
                <div class="bg-stone-100 p-4 rounded-xl text-[11px] text-stone-500 leading-relaxed">
                    <p>保存した記録は「履歴」タブから確認できます。的中率や矢所の傾向を把握しましょう。</p>
                </div>
            </div>
        </div>

        <!-- History View -->
        <div id="view-history" class="hidden w-full max-w-md mx-auto p-4 space-y-4">
            <h2 class="text-xs font-black uppercase text-stone-400 tracking-widest mb-2">最近の練習記録</h2>
            <div id="history-list" class="space-y-3">
                <!-- Records injected here -->
            </div>
        </div>
    </main>

    <!-- Floating AI Button (下部に固定) -->
    <button id="ai-toggle" onclick="toggleChat(true)" class="fixed bottom-6 right-6 z-40 bg-stone-900 text-white w-14 h-14 rounded-full shadow-2xl flex items-center justify-center active:scale-90 transition-all hover:bg-stone-800">
        <i data-lucide="message-circle" class="w-6 h-6 text-white"></i>
    </button>

    <!-- AI Chat Drawer -->
    <div id="chat-overlay" class="fixed inset-0 z-[100] bg-stone-900/40 backdrop-blur-sm hidden flex items-end sm:items-center sm:justify-center" onclick="toggleChat(false)">
        <div id="chat-panel" class="chat-container bg-white w-full sm:w-[400px] h-[85vh] sm:h-[600px] rounded-t-[2.5rem] sm:rounded-3xl flex flex-col shadow-2xl" onclick="event.stopPropagation()">
            <!-- Header -->
            <div class="px-6 py-5 flex justify-between items-center border-b border-stone-100">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-stone-900 rounded-xl flex items-center justify-center text-white">
                        <i data-lucide="sparkles" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="text-sm font-black text-stone-800">AI弓道相談員</h3>
                        <p class="text-[9px] text-emerald-500 font-bold uppercase tracking-tight">Online Advisor</p>
                    </div>
                </div>
                <button onclick="toggleChat(false)" class="text-stone-300 hover:text-stone-900 transition-colors">
                    <i data-lucide="x-circle" class="w-6 h-6"></i>
                </button>
            </div>
            
            <!-- Messages -->
            <div id="chat-messages" class="flex-1 overflow-y-auto p-6 space-y-6 bg-stone-50/50">
                <div class="flex flex-col items-start">
                    <div class="max-w-[85%] px-4 py-3 rounded-2xl text-[12px] bg-white border border-stone-200 text-stone-700 rounded-tl-none shadow-sm">
                        お疲れ様です。今日の稽古はいかがでしたか？<br>「早気の直し方」や「手の内の作り方」など、技術的な相談に回答します。
                    </div>
                </div>
            </div>

            <!-- Input -->
            <div class="p-4 bg-white border-t border-stone-100 flex gap-2 pb-8 sm:pb-4">
                <input id="chat-input" type="text" placeholder="質問を入力してください..." class="flex-1 bg-stone-100 px-5 py-3 rounded-full text-xs outline-none border border-transparent focus:border-stone-200 focus:bg-white transition-all">
                <button onclick="sendChatMessage()" class="bg-stone-900 text-white w-11 h-11 rounded-full flex items-center justify-center active:scale-90 shadow-md">
                    <i data-lucide="arrow-up" class="w-5 h-5"></i>
                </button>
            </div>
        </div>
    </div>

    <script>
        const apiKey = ""; // Runtime provides key
        let currentHits = [];
        let sessionHistory = [];

        // Lucide icons initialization
        lucide.createIcons();

        // 画面切り替え
        function switchTab(tab) {
            const isTarget = tab === 'target';
            document.getElementById('view-target').classList.toggle('hidden', !isTarget);
            document.getElementById('view-history').classList.toggle('hidden', isTarget);
            
            const targetBtn = document.getElementById('tab-target-btn');
            const historyBtn = document.getElementById('tab-history-btn');

            if (isTarget) {
                targetBtn.className = 'px-4 py-1.5 text-[10px] font-bold rounded-full transition-all bg-white shadow-sm text-black';
                historyBtn.className = 'px-4 py-1.5 text-[10px] font-bold rounded-full transition-all text-stone-400';
            } else {
                targetBtn.className = 'px-4 py-1.5 text-[10px] font-bold rounded-full transition-all text-stone-400';
                historyBtn.className = 'px-4 py-1.5 text-[10px] font-bold rounded-full transition-all bg-white shadow-sm text-black';
                renderHistory();
            }
        }

        // 的のクリック処理
        document.getElementById('target-graphic').addEventListener('click', function(e) {
            const rect = this.getBoundingClientRect();
            
            // 的の中心からの距離を計算
            const centerX = rect.width / 2;
            const centerY = rect.height / 2;
            const clickX = e.clientX - rect.left;
            const clickY = e.clientY - rect.top;

            // 的内かどうかの判定 (中心からの距離が半径以内か)
            const distance = Math.sqrt(Math.pow(clickX - centerX, 2) + Math.pow(clickY - centerY, 2));
            const isHit = distance <= (rect.width / 2);

            // 座標をパーセントで保存
            const xPercent = (clickX / rect.width) * 100;
            const yPercent = (clickY / rect.height) * 100;

            addHit(xPercent, yPercent, isHit);
        });

        function addHit(x, y, isHit) {
            currentHits.push({ x, y, isHit });
            const hitEl = document.createElement('div');
            hitEl.className = 'absolute pointer-events-none transition-transform duration-200 scale-0 opacity-0';
            hitEl.style.left = `${x}%`;
            hitEl.style.top = `${y}%`;
            hitEl.style.transform = 'translate(-50%, -50%)';
            
            if (isHit) {
                hitEl.innerHTML = '<div class="w-6 h-6 bg-emerald-500 rounded-full border-4 border-white shadow-lg"></div>';
            } else {
                hitEl.innerHTML = '<div class="text-rose-600 bg-white/80 rounded-full p-0.5 shadow-sm"><i data-lucide="x" class="w-5 h-5"></i></div>';
            }
            
            document.getElementById('hits-container').appendChild(hitEl);
            lucide.createIcons();
            
            // アニメーション表示
            setTimeout(() => {
                hitEl.style.transform = 'translate(-50%, -50%) scale(1)';
                hitEl.style.opacity = '1';
                hitEl.classList.remove('scale-0', 'opacity-0');
            }, 10);
        }

        function clearHits() {
            currentHits = [];
            document.getElementById('hits-container').innerHTML = '';
        }

        function saveSession() {
            if (currentHits.length === 0) return;
            const userName = document.getElementById('user-name').value || "無記名の射手";
            const hitCount = currentHits.filter(h => h.isHit).length;
            const accuracy = Math.round((hitCount / currentHits.length) * 100);
            
            const session = {
                id: Date.now(),
                userName,
                hits: [...currentHits],
                total: currentHits.length,
                hitCount,
                accuracy,
                date: new Date().toLocaleDateString('ja-JP', {month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit'})
            };
            
            sessionHistory.unshift(session);
            clearHits();
            document.getElementById('user-name').value = '';
            switchTab('history');
        }

        function renderHistory() {
            const list = document.getElementById('history-list');
            if (sessionHistory.length === 0) {
                list.innerHTML = `
                    <div class="h-64 flex flex-col items-center justify-center text-stone-300 bg-white rounded-3xl border-2 border-dashed border-stone-200">
                        <i data-lucide="inbox" class="w-10 h-10 mb-2"></i>
                        <p class="text-[11px] font-bold">まだ記録がありません</p>
                    </div>
                `;
            } else {
                list.innerHTML = sessionHistory.map(rec => `
                    <div class="bg-white rounded-2xl p-5 border border-stone-200 flex items-center justify-between shadow-sm">
                        <div class="flex items-center gap-4">
                            <div class="relative w-14 h-14 bg-stone-50 rounded-2xl flex items-center justify-center border border-stone-100 overflow-hidden">
                                <span class="text-sm font-black text-stone-800 z-10">${rec.accuracy}%</span>
                                <div class="absolute bottom-0 left-0 w-full bg-emerald-100" style="height: ${rec.accuracy}%"></div>
                            </div>
                            <div>
                                <div class="text-sm font-black text-stone-800 leading-tight mb-1">${rec.userName}</div>
                                <div class="flex items-center gap-2 text-[10px] text-stone-400 font-bold uppercase tracking-wider">
                                    <span>${rec.date}</span>
                                    <span>•</span>
                                    <span class="text-stone-600">${rec.hitCount} 的中 / ${rec.total} 射</span>
                                </div>
                            </div>
                        </div>
                        <button onclick="deleteSession(${rec.id})" class="text-stone-200 hover:text-rose-400 transition-colors p-2">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </div>
                `).join('');
            }
            lucide.createIcons();
        }

        function deleteSession(id) {
            sessionHistory = sessionHistory.filter(s => s.id !== id);
            renderHistory();
        }

        // AI Chat UI
        function toggleChat(show) {
            const overlay = document.getElementById('chat-overlay');
            const panel = document.getElementById('chat-panel');
            if (show) {
                overlay.classList.remove('hidden');
                setTimeout(() => panel.classList.add('active'), 10);
            } else {
                panel.classList.remove('active');
                setTimeout(() => overlay.classList.add('hidden'), 300);
            }
        }

        async function sendChatMessage() {
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if (!text) return;

            addMessage(text, 'user');
            input.value = '';

            // Loading
            const typingId = 'typing-' + Date.now();
            const typingEl = document.createElement('div');
            typingEl.id = typingId;
            typingEl.className = 'flex items-center gap-2 px-1';
            typingEl.innerHTML = `<div class="w-1.5 h-1.5 bg-stone-300 rounded-full animate-bounce"></div><div class="w-1.5 h-1.5 bg-stone-300 rounded-full animate-bounce" style="animation-delay: 0.2s"></div><div class="w-1.5 h-1.5 bg-stone-300 rounded-full animate-bounce" style="animation-delay: 0.4s"></div>`;
            document.getElementById('chat-messages').appendChild(typingEl);
            scrollToBottom();

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text }] }],
                        systemInstruction: { 
                            parts: [{ text: "あなたは弓道連盟に所属する熟練の指導者です。弓道用語を正しく使い（手の内、離れ、残身など）、ユーザーの相談に簡潔に答えてください。動画等のリンクは出さず、テキストのみでアドバイスしてください。親しみやすくも礼儀正しい口調でお願いします。" }] 
                        }
                    })
                });
                
                const data = await response.json();
                document.getElementById(typingId).remove();
                
                if (data.candidates && data.candidates[0]) {
                    const aiText = data.candidates[0].content.parts[0].text;
                    addMessage(aiText.trim(), 'ai');
                } else {
                    addMessage("申し訳ありません、うまくお答えできませんでした。もう一度お聞きいただけますか？", 'ai');
                }
            } catch (error) {
                document.getElementById(typingId).remove();
                addMessage("現在、相談員が席を外しているようです（通信エラー）。", 'ai');
            }
        }

        function addMessage(text, role) {
            const container = document.getElementById('chat-messages');
            const msgWrapper = document.createElement('div');
            msgWrapper.className = `flex flex-col ${role === 'user' ? 'items-end' : 'items-start'}`;
            
            const msgEl = document.createElement('div');
            msgEl.className = `max-w-[85%] px-4 py-3 rounded-2xl text-[12px] leading-relaxed shadow-sm ${
                role === 'user' ? 'bg-stone-900 text-white rounded-tr-none' : 'bg-white border border-stone-200 text-stone-700 rounded-tl-none'
            }`;
            msgEl.innerText = text;
            
            msgWrapper.appendChild(msgEl);
            container.appendChild(msgWrapper);
            scrollToBottom();
        }

        function scrollToBottom() {
            const container = document.getElementById('chat-messages');
            container.scrollTo({ top: container.scrollHeight, behavior: 'smooth' });
        }

        document.getElementById('chat-input').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') sendChatMessage();
        });

    </script>
</body>
</html>
