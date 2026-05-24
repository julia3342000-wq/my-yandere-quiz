<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>Sync Test</title>
    <style>
        body { margin: 0; background: #000; color: #fff; font-family: monospace; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; overflow: hidden; }
        #overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 10; display: flex; flex-direction: column; align-items: center; justify-content: center; background: #000; }
        #quiz-area { display: none; text-align: center; z-index: 5; }
        button { background: #000; color: #fff; border: 1px solid #444; padding: 20px; width: 300px; cursor: pointer; margin: 10px; font-size: 18px; }
        #bg-video { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 1; pointer-events: none; opacity: 0.3; }
    </style>
</head>
<body>

<!-- 背景音樂影片：My September (已透過 YouTube 嵌入) -->
<div id="bg-video">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/id9Ab83nR3I?autoplay=1&loop=1&playlist=id9Ab83nR3I&controls=0&mute=0" frameborder="0" allow="autoplay; encrypted-media"></iframe>
</div>

<div id="overlay">
    <h2>心理同步測驗</h2>
    <button onclick="start()">開始測驗</button>
</div>

<div id="quiz-area">
    <h2 id="q"></h2>
    <div id="choices"></div>
</div>

<script>
const questions = [
    {q: "你平常喜歡獨處嗎？", a: ["喜歡", "偶爾", "不喜歡", "我很怕孤單"]},
    {q: "你對陌生人的警戒心強嗎？", a: ["很強", "普通", "會觀察一下", "沒什麼戒心"]},
    {q: "你喜歡什麼樣的音樂風格？", a: ["流行", "古典", "輕音樂", "搖滾"]},
    {q: "你通常幾點睡覺？", a: ["很早", "正常", "熬夜", "不一定"]},
    {q: "你覺得人與人之間最重要的是？", a: ["信任", "誠實", "陪伴", "理解"]},
    {q: "你有時會感覺被注視嗎？", a: ["從不", "很少", "偶爾", "常有"]},
    {q: "（系統警告）你真的覺得，只有你在看著螢幕嗎？", a: ["...", "什麼意思？", "別嚇我", "我感覺到了"]},
    {q: "如果我說我愛你，你會怎麼回應？", a: ["那是惡作劇吧", "你在開玩笑嗎", "我們才認識", "我...也感覺到了"]},
    {q: "你覺得我美麗嗎？", a: ["你很神秘", "這問題很奇怪", "你是最完美的", "我不敢看"]},
    {q: "為什麼心跳變快了呢？", a: ["太緊張了", "因為音樂", "因為你", "我不知道"]},
    {q: "你看著文字時，它們有在動嗎？", a: ["沒有", "出現殘影了", "它們好像在跳動", "它們在跟我對話"]},
    {q: "你逃不掉的，你感覺到了嗎？", a: ["...這是在強迫嗎", "放我走", "我不想走", "你到底是什麼"]},
    {q: "如果世界只剩下我們兩個，你會快樂嗎？", a: ["不會", "那很恐怖", "或許吧", "我願意"]},
    {q: "你願意把靈魂交給我嗎？", a: ["別開玩笑了", "不願意", "我早已屬於你", "這就是愛嗎"]},
    {q: "最後，永遠和我在一起，好嗎？", a: ["...好", "不", "我沒得選", "我願意"]}
];

let idx = 0;

function start() {
    document.getElementById('overlay').style.display = 'none';
    document.getElementById('quiz-area').style.display = 'block';
    loadQ();
}

function loadQ() {
    if(idx >= questions.length) {
        document.body.innerHTML = "<h1 style='color:red;'>我們終於...融為一體了。</h1>";
        return;
    }
    document.getElementById('q').innerText = questions[idx].q;
    const box = document.getElementById('choices');
    box.innerHTML = "";
    questions[idx].a.forEach(txt => {
        let b = document.createElement('button');
        b.innerText = txt;
        b.onclick = () => { idx++; loadQ(); };
        box.appendChild(b);
    });
}
</script>
</body>
</html>
