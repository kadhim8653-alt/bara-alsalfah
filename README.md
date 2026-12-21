<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لعبة برا السالفة</title>
    <style>
        :root {
            --primary: #6c5ce7;
            --primary-dark: #5649c0;
            --accent: #00b894;
            --danger: #ff7675;
            --bg: #1e1e2e;
            --card: #2d2d44;
            --text: #ffffff;
            --text-muted: #b2bec3;
        }

        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 15px;
        }

        .container {
            width: 100%;
            max-width: 420px;
            background: var(--card);
            border-radius: 24px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            text-align: center;
        }

        h1 {
            font-size: 1.8rem;
            margin-bottom: 5px;
            color: #a29bfe;
        }

        p.subtitle {
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-bottom: 20px;
        }

        .section-title {
            text-align: right;
            font-size: 0.95rem;
            margin-bottom: 8px;
            color: #dfe6e9;
            font-weight: bold;
        }

        .categories {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .cat-btn {
            background: #3b3b58;
            border: 2px solid transparent;
            color: white;
            padding: 12px;
            border-radius: 12px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }

        .cat-btn.active {
            border-color: var(--primary);
            background: rgba(108, 92, 231, 0.2);
        }

        .input-group {
            display: flex;
            gap: 8px;
            margin-bottom: 12px;
        }

        input[type="text"] {
            flex: 1;
            padding: 12px;
            border-radius: 12px;
            border: none;
            background: #3b3b58;
            color: white;
            font-size: 1rem;
            outline: none;
        }

        .btn-add {
            background: var(--accent);
            color: white;
            border: none;
            padding: 0 18px;
            border-radius: 12px;
            font-weight: bold;
            cursor: pointer;
            font-size: 1.2rem;
        }

        .players-list {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 20px;
            min-height: 35px;
        }

        .player-tag {
            background: #3b3b58;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .player-tag span {
            color: var(--danger);
            cursor: pointer;
            font-weight: bold;
        }

        .btn-main {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 14px;
            background: var(--primary);
            color: white;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 4px 0 var(--primary-dark);
            transition: 0.1s;
            margin-top: 10px;
        }

        .btn-main:active {
            transform: translateY(2px);
        }

        .role-card {
            background: #3b3b58;
            border-radius: 18px;
            padding: 35px 20px;
            margin: 20px 0;
            border: 2px dashed #6c5ce7;
        }

        .role-title {
            font-size: 1.6rem;
            font-weight: bold;
            margin: 15px 0;
        }

        .timer {
            font-size: 3rem;
            font-weight: bold;
            color: var(--accent);
            margin: 20px 0;
            font-variant-numeric: tabular-nums;
        }

        .vote-grid {
            display: grid;
            gap: 10px;
            margin-top: 15px;
        }

        .vote-btn {
            background: #3b3b58;
            color: white;
            border: 2px solid #4b4b6e;
            padding: 14px;
            border-radius: 12px;
            font-size: 1.05rem;
            font-weight: bold;
            cursor: pointer;
        }

        .vote-btn:hover {
            border-color: var(--danger);
        }

        .hidden {
            display: none;
        }
    </style>
</head>
<body>

<div class="container">
    <!-- 1. شاشة الإعداد -->
    <div id="setup-screen">
        <h1>🕵️‍♂️ برا السالفة</h1>
        <p class="subtitle">اختر التصنيف وأضف أسماء اللاعبين (3 على الأقل)</p>

        <div class="section-title">اختر التصنيف:</div>
        <div class="categories">
            <button class="cat-btn active" onclick="selectCategory('food', this)">🍔 أكلات</button>
            <button class="cat-btn" onclick="selectCategory('anime', this)">⚔️ أنمي</button>
            <button class="cat-btn" onclick="selectCategory('countries', this)">🌍 دول ومدن</button>
            <button class="cat-btn" onclick="selectCategory('animals', this)">🦁 حيوانات</button>
        </div>

        <div class="section-title">اللاعبون (<span id="player-count">0</span>):</div>
        <div class="input-group">
            <input type="text" id="player-input" placeholder="اكتب اسم اللاعب..." onkeypress="handleEnter(event)">
            <button class="btn-add" onclick="addPlayer()">+</button>
        </div>

        <div class="players-list" id="players-list"></div>

        <button class="btn-main" onclick="startGame()">ابدأ اللعبة 🚀</button>
    </div>

    <!-- 2. شاشة تمرير الجوال -->
    <div id="pass-screen" class="hidden">
        <h2>📱 أعطوا الجوال لـ:</h2>
        <div class="role-card">
            <div class="role-title" id="current-player-name" style="color: #a29bfe; font-size: 2rem;">أحمد</div>
            <p style="color: var(--text-muted);">تأكد أن لا أحد يرى الشاشة غيرك!</p>
        </div>
        <button class="btn-main" onclick="revealRole()">اكشف دوري 👀</button>
    </div>

    <!-- 3. شاشة كشف الدور -->
    <div id="reveal-screen" class="hidden">
        <h3 id="reveal-player-title">دور: أحمد</h3>
        <div class="role-card" id="role-box"></div>
        <button class="btn-main" onclick="nextPlayer()">فهمت، التالي ⬅️</button>
    </div>

    <!-- 4. شاشة الأسئلة والنقاش -->
    <div id="discussion-screen" class="hidden">
        <h2>🗣️ وقت الأسئلة!</h2>
        <p class="subtitle">اسألوا بعض أسئلة ذكية لكشف اللي برا السالفة بدون ما تحرقون الكلمة!</p>
        <div class="timer" id="timer-display">03:00</div>
        <button class="btn-main" style="background: var(--danger); box-shadow: 0 4px 0 #d63031;" onclick="startVoting()">انتهى النقاش / تصويت 🗳️</button>
    </div>

    <!-- 5. شاشة التصويت -->
    <div id="vote-screen" class="hidden">
        <h2>🕵️‍♂️ من تتوقعون برا السالفة؟</h2>
        <p class="subtitle">اتفقوا على شخص واحد واضغطوا على اسمه:</p>
        <div class="vote-grid" id="vote-buttons"></div>
    </div>

    <!-- 6. شاشة النتيجة -->
    <div id="result-screen" class="hidden">
        <h2 id="result-header" style="margin-bottom: 15px;">النتيجة!</h2>
        <div class="role-card">
            <p style="color: var(--text-muted); margin-bottom: 8px;">اللي كان برا السالفة هو:</p>
            <div class="role-title" id="actual-impostor" style="color: var(--danger);">سعد</div>
            <hr style="border-color: #4b4b6e; margin: 15px 0;">
            <p style="color: var(--text-muted); margin-bottom: 8px;">والسالفة كانت:</p>
            <div class="role-title" id="actual-word" style="color: var(--accent);">كبسة</div>
        </div>
        <button class="btn-main" onclick="resetToSetup()">جولة جديدة 🔄</button>
    </div>
</div>

<script>
    const wordsData = {
        food: ["كبسة", "شاورما", "بيتزا", "سوشي", "برجر", "مندي", "كنافة", "فلافل", "ورق عنب", "بروستد"],
        anime: ["ناروتو", "ون بيس", "هجوم العمالقة", "دراغون بول", "ديث نوت", "قاتل الشياطين", "هنتر x هنتر", "جوجوتسو كايسن", "كونان", "بليتش"],
        countries: ["السعودية", "اليابان", "مصر", "تركيا", "فرنسا", "إيطاليا", "البرازيل", "الإمارات", "كوريا الجنوبية", "إسبانيا"],
        animals: ["أسد", "بطريق", "زرافة", "دلفين", "صقر", "كنغر", "باندا", "تمساح", "فهد", "أخطبوط"]
    };

    let selectedCategory = 'food';
    let players = [];
    let currentTurn = 0;
    let impostorIndex = 0;
    let secretWord = '';
    let timerInterval;

    function selectCategory(cat, btn) {
        selectedCategory = cat;
        document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
    }

    function handleEnter(e) {
        if (e.key === 'Enter') addPlayer();
    }

    function addPlayer() {
        const input = document.getElementById('player-input');
        const name = input.value.trim();
        if (name && !players.includes(name)) {
            players.push(name);
            input.value = '';
            renderPlayers();
        }
    }

    function removePlayer(index) {
        players.splice(index, 1);
        renderPlayers();
    }

    function renderPlayers() {
        const list = document.getElementById('players-list');
        document.getElementById('player-count').innerText = players.length;
        list.innerHTML = players.map((p, i) => 
            '<div class="player-tag">' + p + ' <span onclick="removePlayer(' + i + ')">×</span></div>'
        ).join('');
    }

