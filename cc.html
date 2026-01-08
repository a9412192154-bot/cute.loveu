<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>⋆⸜ 🎀 三麗鷗靈魂伴侶診斷 🎀 ⸝⋆</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root { --main-pink: #FFB6C1; --soft-pink: #FFF0F3; --deep-pink: #FF758F; }
        body { 
            background-color: #FFF9FA; 
            color: #5A5A5A; 
            text-align: center;
            font-family: "PingFang TC", "Microsoft JhengHei", sans-serif;
            margin: 0;
            overflow-x: hidden;
        }
        .container { padding: 25px; max-width: 500px; margin: 0 auto; }
        .title-box { font-size: 1.6rem; font-weight: bold; color: var(--deep-pink); margin-top: 20px; }
        .cover-img { width: 90%; border-radius: 30px; margin: 25px 0; box-shadow: 0 10px 25px rgba(255, 182, 193, 0.4); }
        
        .start-btn {
            background: var(--deep-pink); color: white; border: none; padding: 15px 50px;
            border-radius: 50px; font-size: 1.1rem; cursor: pointer; transition: 0.3s;
        }

        /* 選擇區樣式 */
        .section-title { font-size: 1.1rem; margin: 20px 0 10px; color: var(--deep-pink); font-weight: bold; }
        .scroll-row {
            display: flex; overflow-x: auto; gap: 12px; padding: 10px 5px;
            scrollbar-width: none; -webkit-overflow-scrolling: touch;
        }
        .scroll-row::-webkit-scrollbar { display: none; }
        .opt-card {
            min-width: 100px; padding: 15px 10px; background: white; border-radius: 20px;
            border: 2px solid var(--soft-pink); cursor: pointer; transition: 0.2s; font-size: 0.9rem;
        }
        .opt-card.active { background: var(--soft-pink); border-color: var(--deep-pink); transform: translateY(-5px); }

        /* 結果畫面樣式 */
        #result-screen { 
            display: none; 
            animation: fadeIn 0.8s ease-in-out; 
            background: white; 
            border-radius: 40px; 
            padding: 30px 20px;
            margin-top: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.05);
        }
        .analysis-box { 
            text-align: left; background: var(--soft-pink); 
            padding: 20px; border-radius: 25px; margin-top: 20px; 
            line-height: 1.8; font-size: 0.95rem;
        }
        .tag { color: var(--deep-pink); font-weight: bold; }

        @keyframes fadeIn { from { opacity: 0; transform: scale(0.9); } to { opacity: 1; transform: scale(1); } }
    </style>
</head>
<body>

<div class="container">
    <div id="welcome">
        <div class="title-box">⋆⸜ 🎀 𝒮𝒶𝓃𝓇𝒾𝑜 𝒬𝓊𝒾𝓏 🎀 ⸝⋆</div>
        <img src="images.PNG" class="cover-img">
        <p>ᶻᶻᶻ 🪿 找到與妳靈魂共振的大明星... 𐙚</p>
        <button class="start-btn" onclick="startQuiz()">開始我的診斷 𐭩</button>
    </div>

    <div id="quiz-area" style="display:none;">
        <p style="font-size: 0.9rem; color: #aaa;">‧₊˚ ☁️ 選擇後將無法更改喔 𐐪𐑂</p>
        
        <div class="section-title">‧₊˚ ♈️ 選擇妳的專屬星座</div>
        <div class="scroll-row" id="z-list">
            <div class="opt-card" onclick="selectZ(this, '牡羊', '火象')">♈️ 牡羊</div>
            <div class="opt-card" onclick="selectZ(this, '金牛', '土象')">♉️ 金牛</div>
            <div class="opt-card" onclick="selectZ(this, '雙子', '風象')">♊️ 雙子</div>
            <div class="opt-card" onclick="selectZ(this, '巨蟹', '水象')">♋️ 巨蟹</div>
            <div class="opt-card" onclick="selectZ(this, '獅子', '火象')">♌️ 獅子</div>
            <div class="opt-card" onclick="selectZ(this, '處女', '土象')">♍️ 處女</div>
            <div class="opt-card" onclick="selectZ(this, '天秤', '風象')">♎️ 天秤</div>
            <div class="opt-card" onclick="selectZ(this, '天蠍', '水象')">♏️ 天蠍</div>
            <div class="opt-card" onclick="selectZ(this, '射手', '火象')">♐️ 射手</div>
            <div class="opt-card" onclick="selectZ(this, '摩羯', '土象')">♑️ 摩羯</div>
            <div class="opt-card" onclick="selectZ(this, '水瓶', '風象')">♒️ 水瓶</div>
            <div class="opt-card" onclick="selectZ(this, '雙魚', '水象')">♓️ 雙魚</div>
        </div>

        <div class="section-title">‧₊˚ 🎀 選擇感應的角色</div>
        <div class="scroll-row" id="c-list">
            <div class="opt-card" onclick="selectC(this, 'Hello Kitty')">Hello Kitty</div>
            <div class="opt-card" onclick="selectC(this, '布丁狗')">布丁狗</div>
            <div class="opt-card" onclick="selectC(this, '大耳狗')">大耳狗</div>
            <div class="opt-card" onclick="selectC(this, '美樂蒂')">美樂蒂</div>
            <div class="opt-card" onclick="selectC(this, '酷洛米')">酷洛米</div>
            <div class="opt-card" onclick="selectC(this, '雙星仙子')">雙星仙子</div>
        </div>

        <button class="start-btn" style="margin-top: 30px;" onclick="generateResult()">生成我的靈魂五角星 ✩₊˚</button>
    </div>

    <div id="result-screen">
        <div style="font-size: 1.4rem; font-weight: bold; color: var(--deep-pink);" id="res-title"></div>
        <p style="font-size: 0.8rem; color: #999;">˗ˏˋ 🔮 診斷報告已鎖定 ˎˊ˗</p>
        
        <canvas id="myRadar" style="margin: 20px 0;"></canvas>

        <div class="analysis-box">
            <div><span class="tag">✦ 星座語錄：</span><span id="z-comment"></span></div>
            <div style="margin-top: 10px;"><span class="tag">✦ 角色印象：</span><span id="c-comment"></span></div>
            <hr style="border: 0.5px dashed #FFB6C1; margin: 15px 0;">
            <div><span class="tag">✦ 組合評語：</span><span id="combo-comment"></span></div>
        </div>
        
        <button class="start-btn" style="margin-top: 25px; background: #eee; color: #999;" onclick="location.reload()">重新測驗 𖦹</button>
    </div>
</div>

<script>
    let selZ = ""; let selZType = ""; let selC = ""; let myRadar = null;

    function startQuiz() {
        document.getElementById('welcome').style.display = 'none';
        document.getElementById('quiz-area').style.display = 'block';
    }

    function selectZ(el, name, type) {
        selZ = name; selZType = type;
        const btns = document.getElementById('z-list').children;
        for (let b of btns) b.classList.remove('active');
        el.classList.add('active');
    }

    function selectC(el, name) {
        selC = name;
        const btns = document.getElementById('c-list').children;
        for (let b of btns) b.classList.remove('active');
        el.classList.add('active');
    }

    function generateResult() {
        if (!selZ || !selC) return alert("妳還沒選好喔 (⸝⸝o̴̶̷᷄ ·̭ o̴̶̷̥᷅⸝⸝)");

        // 隱藏選擇區，顯示結果區
        document.getElementById('quiz-area').style.display = 'none';
        document.getElementById('result-screen').style.display = 'block';

        // 設定標題與評語
        document.getElementById('res-title').innerText = `✨ ${selZ}座 × ${selC} ✨`;
        
        const zTexts = {
            '火象': '妳擁有像火一樣的熱情與行動力，總是人群中的發光體！ (ง🔥◡🔥)ง',
            '土象': '踏實與優雅並存的妳，給人滿滿的安全感與穩定力 🌿',
            '風象': '妳的靈魂自由且聰明，總能帶給身邊的人新鮮的靈感 ☁️',
            '水象': '妳擁有最細膩的情感，能溫柔地包容世界的一切 (⸝⸝ᵕᴗᵕ⸝⸝)'
        };

        const cTexts = {
            'Hello Kitty': '像 Kitty 一樣優秀且精緻，生活充滿了閃閃發光的儀式感 🎀',
            '布丁狗': '軟綿綿的慵懶魅力，妳就像布丁一樣讓人感到超級療癒 🍮',
            '大耳狗': '純淨無暇的代表，妳的溫柔足以融化所有的不快樂 ☁️',
            '美樂蒂': '天真爛漫的小仙女，保持著最純粹的赤子之心 🌷',
            '酷洛米': '率性又叛逆，但內心卻比誰都還要真誠可愛！ 😈',
            '雙星仙子': '自帶夢幻與神秘感，妳的世界是一場無止盡的流星雨 ⭐️'
        };

        const combos = [
            `這是一個充滿奇蹟的組合！${selZ}的特質與${selC}的性格產生了超強磁場 ⚡️`,
            `命中註定的相遇！妳們的靈魂在這一刻完全重疊了 (๑˃̵ᴗ˂̵)و`,
            `這組合太精緻了！妳與${selC}將共同編織最美的回憶 ⋆⸜🫧⸝⋆`
        ];

        document.getElementById('z-comment').innerText = zTexts[selZType];
        document.getElementById('c-comment').innerText = cTexts[selC];
        document.getElementById('combo-comment').innerText = combos[Math.floor(Math.random() * combos.length)];

        // 繪製五角星圖
        const scores = Array.from({length: 5}, () => Math.floor(Math.random() * 20) + 80);
        const ctx = document.getElementById('myRadar').getContext('2d');
        myRadar = new Chart(ctx, {
            type: 'radar',
            data: {
                labels: ['魅力值', '契合度', '幸運', '浪漫', '活力'],
                datasets: [{
                    data: scores,
                    backgroundColor: 'rgba(255, 117, 143, 0.2)',
                    borderColor: '#FF758F',
                    pointBackgroundColor: '#FF758F',
                    borderWidth: 3
                }]
            },
            options: {
                scales: { r: { min: 0, max: 100, ticks: { display: false } } },
                plugins: { legend: { display: false } }
            }
        });
    }
</script>
</body>
</html>
