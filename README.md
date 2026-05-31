# Ai-Lott-
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Auto AI Lottery</title>

<style>
body{
    font-family: Arial;
    background:#0f172a;
    color:white;
    text-align:center;
    padding:50px;
}

button{
    padding:15px 30px;
    font-size:18px;
    background:#22c55e;
    border:none;
    border-radius:10px;
    cursor:pointer;
}

.box{margin-top:20px;font-size:20px;}
</style>
</head>

<body>

<h1>🔥 AUTO AI SYSTEM</h1>

<button onclick="runAI()">RUN AUTO AI</button>

<div class="box" id="result"></div>

<script>

// =========================
// 🔄 LOAD DATA AUTO
// =========================
let history = [];

async function loadData(){
    let res = await fetch("history.json");
    history = await res.json();
}

// =========================
// 📊 AI LOGIC
// =========================
function runAI(){

    let freq = {};

    history.forEach(x=>{
        freq[x] = (freq[x]||0)+1;
    });

    let best3 = Object.keys(freq).reduce((a,b)=>
        freq[a]>freq[b]?a:b
    );

    let freq2 = {};

    history.forEach(x=>{
        let last2 = x % 100;
        freq2[last2] = (freq2[last2]||0)+1;
    });

    let best2 = Object.keys(freq2).reduce((a,b)=>
        freq2[a]>freq2[b]?a:b
    );

    document.getElementById("result").innerHTML =
    "👑 3 ตัวบน: " + best3.padStart(3,'0') + "<br>" +
    "🎯 2 ตัวล่าง: " + best2.padStart(2,'0');
}

// โหลดข้อมูลอัตโนมัติ
loadData();

</script>

</body>
</html>
