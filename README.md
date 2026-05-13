<!DOCTYPE html>
<html lang="zh-HK">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>廣東話口語1分鐘隨機挑戰</title>
    <style>
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: #f0f2f5;
            display: flex;
            flex-content: center;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .container {
            background-color: white;
            padding: 30px;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            text-align: center;
            width: 90%;
            max-width: 450px;
        }
        h1 { color: #333; font-size: 24px; margin-bottom: 25px; }
        
        /* 滾動話題區域 */
        .topic-box {
            height: 80px;
            overflow: hidden;
            position: relative;
            border: 2px solid #007bff;
            border-radius: 8px;
            background: #f8f9fa;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        #topic-text {
            font-size: 20px;
            font-weight: bold;
            color: #007bff;
            transition: transform 0.1s ease-in-out;
            padding: 0 10px;
        }

        /* 倒計時 */
        .timer {
            font-size: 48px;
            font-weight: bold;
            color: #333;
            margin: 20px 0;
            font-variant-numeric: tabular-nums;
        }

        /* 按鈕樣式 */
        button {
            font-size: 16px;
            padding: 12px 24px;
            margin: 5px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }
        .btn-primary { background-color: #007bff; color: white; }
        .btn-success { background-color: #28a745; color: white; }
        .btn-danger { background-color: #dc3545; color: white; }
        button:disabled { background-color: #cccccc; cursor: not-allowed; }

        /* AI 提示詞區域 */
        .ai-section {
            margin-top: 25px;
            padding-top: 20px;
            border-top: 1px solid #eee;
            text-align: left;
            display: none;
        }
        .ai-section h3 { margin: 0 0 10px 0; font-size: 16px; color: #555; }
        textarea {
            width: 100%;
            height: 100px;
            box-sizing: border-box;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            resize: none;
            background: #f9f9f9;
            font-size: 14px;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>💬 廣東話口語 1分鐘挑戰</h1>
    
    <!-- 話題滾動區 -->
    <div class="topic-box">
        <div id="topic-text">点击下方按钮抽取话题</div>
    </div>
    <button class="btn-primary" id="draw-btn" onclick="startTopicRoulette()">🎲 抽取話題</button>
    
    <!-- 倒計時區 -->
    <div class="timer" id="timer-display">01:00</div>
    
    <div>
        <button class="btn-success" id="start-btn" onclick="startChallenge()" disabled>▶️ 開始挑戰 (並錄音)</button>
        <button class="btn-danger" id="stop-btn" onclick="stopChallenge()" disabled>⏹️ 結束挑戰</button>
    </div>

    <!-- AI 分析提示詞 -->
    <div class="ai-section" id="ai-section">
        <h3>🤖 第一步：下載你的錄音檔</h3>
        <div id="audio-container" style="margin-bottom: 15px;"></div>
        <h3>🤖 第二步：複製下方提示詞，連同錄音發給 AI</h3>
        <textarea id="prompt-text" readonly></textarea>
        <button class="btn-primary" style="width:100%; margin: 10px 0 0 0;" onclick="copyPrompt()">📋 複製 AI 提示詞</button>
    </div>
</div>

<script>
    // 預設廣東話隨機話題庫
    const topics = [
        "分享一個你最難忘的旅行經歷。",
        "如果你中了彩票頭獎，第一件事會做什麼？",
        "你認為人工智能（AI）會取代人類的工作嗎？",
        "介紹一種你最喜歡的香港道地美食。",
        "你理想中的週末是一步怎樣度過的？",
        "網購和實體店購物，你更喜歡哪一個？為什麼？",
        "如果你可以擁有一種超能力，你想選什麼？",
        "談談你對「工作與生活平衡（Work-Life Balance）」的看法。",
        "分享一部對你影響最深的電影或書籍。",
        "你覺得學習一門新語言最困難的地方在哪裡？"
    ];

    let rouletteInterval;
    let timerInterval;
    let currentTopic = "";
    let timeRemaining = 60; // 1分鐘倒計時上限
    let timeElapsed = 0;    // 實際講了多少秒
    let isChallenging = false;
    
    // 錄音相關變數
    let mediaRecorder;
    let audioChunks = [];

    // 1. 隨機話題上下滾動效果
    function startTopicRoulette() {
        if(isChallenging) return;
        document.getElementById("draw-btn").disabled = true;
        document.getElementById("start-btn").disabled = true;
        document.getElementById("ai-section").style.display = "none";
        
        let counter = 0;
        clearInterval(rouletteInterval);
        
        rouletteInterval = setInterval(() => {
            const randomIndex = Math.floor(Math.random() * topics.length);
            const topicText = document.getElementById("topic-text");
            topicText.innerText = topics[randomIndex];
            // 模擬上下滾動震動視覺
            topicText.style.transform = counter % 2 === 0 ? "translateY(-5px)" : "translateY(5px)";
            counter++;
            
            if (counter > 15) { // 滾動15次後停止
                clearInterval(rouletteInterval);
                topicText.style.transform = "translateY(0)";
                currentTopic = topics[randomIndex];
                document.getElementById("draw-btn").disabled = false;
                document.getElementById("start-btn").disabled = false;
                document.getElementById("timer-display").innerText = "01:00";
                document.getElementById("timer-display").style.color = "#333";
            }
        }, 100);
    }

    // 2. 開始挑戰與倒計時（包含啟用瀏覽器錄音）
    async function startChallenge() {
        audioChunks = [];
        try {
            const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
            mediaRecorder = new MediaRecorder(stream);
            mediaRecorder.ondataavailable = event => audioChunks.push(event.data);
            mediaRecorder.onstop = exportAudio;
            mediaRecorder.start();
        } catch (err) {
            alert("無法開啟麥克風，但你仍可繼續挑戰倒計時。請檢查瀏覽器錄音權限。");
        }

        isChallenging = true;
        timeRemaining = 60;
        timeElapsed = 0;
        
        document.getElementById("draw-btn").disabled = true;
        document.getElementById("start-btn").disabled = true;
        document.getElementById("stop-btn").disabled = false;
        
        clearInterval(timerInterval);
        timerInterval = setInterval(() => {
            timeRemaining--;
            timeElapsed++;
            
            // 顯示倒計時
            if (timeRemaining >= 0) {
                let mins = String(Math.floor(timeRemaining / 60)).padStart(2, '0');
                let secs = String(timeRemaining % 60).padStart(2, '0');
                document.getElementById("timer-display").innerText = `${mins}:${secs}`;
            } else {
                // 超過1分鐘後，字體變紅並顯示正向計時（如講了2分鐘）
                document.getElementById("timer-display").style.color = "#dc3545";
                let mins = String(Math.floor(timeElapsed / 60)).padStart(2, '0');
                let secs = String(timeElapsed % 60).padStart(2, '0');
                document.getElementById("timer-display").innerText = `${mins}:${secs} (已超時)`;
            }
        }, 1000);
    }

    // 3. 結束挑戰
    function stopChallenge() {
        clearInterval(timerInterval);
        isChallenging = false;
        
        if (mediaRecorder && mediaRecorder.state !== "inactive") {
            mediaRecorder.stop();
            mediaRecorder.stream.getTracks().forEach(track => track.stop()); // 關閉麥克風
        }

        document.getElementById("draw-btn").disabled = false;
        document.getElementById("start-btn").disabled = false;
        document.getElementById("stop-btn").disabled = true;
        
        generatePrompt();
    }

    // 處理錄音輸出
    function exportAudio() {
        const audioBlob = new Blob(audioChunks, { type: 'audio/mp3' });
        const audioUrl = URL.createObjectURL(audioBlob);
        const container = document.getElementById("audio-container");
        container.innerHTML = `<audio src="${audioUrl}" controls style="width:100%;"></audio>`;
        document.getElementById("ai-section").style.display = "block";
    </div>

    // 生成給 AI 的高效分析提示詞
    function generatePrompt() {
        let finalMins = Math.floor(timeElapsed / 60);
        let finalSecs = timeElapsed % 60;
        
        let prompt = `我正在練習廣東話（粵語）口語。我剛剛針對話題：\n「${currentTopic}」\n進行了 ${finalMins} 分鐘 ${finalSecs} 秒的即興演說。並上傳了錄音檔。\n\n請你扮演專業的廣東話老師，聽我的錄音並做出以下分析：\n1. 語音發音：指出我哪些字音、聲調（九聲六調）發得不準確，並給出正確拼音（粵拼）與糾正建議。\n2. 道地用詞：分析我是否有使用不自然的普通話直譯句式。請幫我改成香港人日常最道地、最口語化的粵語表達方式。`;
        
        document.getElementById("prompt-text").value = prompt;
    }

    // 複製提示詞功能
    function copyPrompt() {
        const textarea = document.getElementById("prompt-text");
        textarea.select();
        document.execCommand("copy");
        alert("提示詞已複製！請將錄音檔和提示詞一起發給 ChatGPT / Claude 進行分析。");
    }
</script>

</body>
</html>