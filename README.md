# my-quiz-game

<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>你有多了解我？｜好友測驗</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:25px 16px;min-height:100vh;
 background:#101014;color:#f5f5f5;
 font-family:Arial,"Noto Sans TC",sans-serif;
}
main{max-width:440px;margin:auto}
.tag{color:#c7a8ff;letter-spacing:4px;font-size:12px}
h1{font-size:32px;margin:18px 0 10px}
.sub{color:#aaa;line-height:1.8;font-size:14px}
.card{
 background:#1c1c23;border:1px solid #34343d;
 border-radius:18px;padding:22px;margin-top:22px;
}
input{
 width:100%;padding:15px;border-radius:10px;
 border:1px solid #484852;background:#111116;
 color:white;font-size:16px;margin:12px 0;
}
button{
 width:100%;padding:15px;border:0;border-radius:10px;
 background:#c7a8ff;color:#17121f;
 font-size:16px;font-weight:bold;margin-top:12px;
}
button:disabled{opacity:.4}
.option{
 background:#292932;color:white;text-align:left;
 border:1px solid #444450;margin-top:10px;
}
.option.chosen{border:2px solid #c7a8ff;background:#393044}
h2{font-size:20px}
.progress{height:6px;background:#383841;border-radius:10px;margin:15px 0}
.bar{height:6px;background:#c7a8ff;border-radius:10px;width:0}
.small{font-size:12px;color:#999}
.score{font-size:44px;color:#c7a8ff;font-weight:bold}
.rank{display:flex;justify-content:space-between;
 padding:12px 0;border-bottom:1px solid #34343d}
.hidden{display:none}
</style>
</head>
<body>
<main>
<div class="tag">✦ WHO KNOWS ME?</div>
<p style="color:#c7a8ff;font-size:14px">好友默契挑戰</p>
<h1>你有多了解我？</h1>
<p class="sub">8 道題目 · 滿分 100<br>
答對越多，分數越高！輸入你的名字開始挑戰。</p>

<section class="card" id="home">
<label>你的名字</label>
<input id="name" maxlength="18" placeholder="輸入名字">
<button onclick="start()">開始挑戰 →</button>
</section>

<section class="card hidden" id="quiz">
<div class="small" id="count"></div>
<div class="progress"><div class="bar" id="bar"></div></div>
<h2 id="question"></h2>
<div id="options"></div>
<button id="next" disabled onclick="next()">下一題 →</button>
</section>

<section class="card hidden" id="result">
<div class="small">CHALLENGE COMPLETED</div>
<h2>🎉 挑戰完成！</h2>
<p id="player"></p>
<div class="score" id="score"></div>
<p id="message" class="sub"></p>
<button onclick="again()">再玩一次</button>
</section>

<section class="card">
<h2>🏆 排行榜</h2>
<p class="small">本裝置紀錄</p>
<div id="ranking"></div>
</section>
<p class="small" style="text-align:center;margin-top:25px">
MADE FOR FRIENDS ✦
</p>
</main>

<script>
const data=[
["我喜歡的顏色？",["黑色","白色","藍色","紅色"],"黑色"],
["我最愛的運動？",["籃球","棒球","足球","排球"],"棒球"],
["我最喜歡的遊戲？",["FREE FIRE","Roblox","Minecraft","傳說對決"],"FREE FIRE"],
["我的生日？",["5月2日","2月5日","5月20日","12月5日"],"5月2日"],
["我最喜歡的球星？",["Kobe","CURRY","Jordan","LeBron"],"CURRY"],
["我的夢想？",["BMW M4","Benz","Porsche","法拉利"],"BMW M4"],
["我最常提起的歷史人物？",["秦始皇","孫中山","蔣介石","成吉思汗"],"蔣介石"],
["我是帥哥嗎？",["是","不是"],"是"]
];

let i=0,points=0,chosen="",username="";

function start(){
 username=document.getElementById("name").value.trim();
 if(!username){alert("請輸入名字！");return}
 document.getElementById("home").classList.add("hidden");
 document.getElementById("result").classList.add("hidden");
 document.getElementById("quiz").classList.remove("hidden");
 i=0;points=0;show();
}

function show(){
 chosen="";
 document.getElementById("next").disabled=true;
 document.getElementById("count").textContent=
 "QUESTION "+(i+1)+" / 8";
 document.getElementById("bar").style.width=((i+1)/8*100)+"%";
 document.getElementById("question").textContent=data[i][0];
 const box=document.getElementById("options");
 box.innerHTML="";
 data[i][1].forEach(option=>{
  const b=document.createElement("button");
  b.className="option";
  b.textContent=option;
  b.onclick=()=>{
   chosen=option;
   document.querySelectorAll(".option").forEach(x=>x.classList.remove("chosen"));
   b.classList.add("chosen");
   document.getElementById("next").disabled=false;
  };
  box.appendChild(b);
 });
}

function next(){
 if(!chosen)return;
 if(chosen===data[i][2])points+=12.5;
 i++;
 if(i<8)show();
 else finish();
}

function finish(){
 document.getElementById("quiz").classList.add("hidden");
 document.getElementById("result").classList.remove("hidden");
 document.getElementById("player").textContent=username+" 的挑戰成績";
 document.getElementById("score").textContent=points+"/100";
 document.getElementById("message").textContent=
 points===100?"太厲害了！完全了解我！":
 points>=75?"很棒！你真的很了解我！":
 points>=50?"還不錯，繼續加油！":"下次再來挑戰我吧！";

 let list=JSON.parse(localStorage.getItem("myQuizRank")||"[]");
 list.push({name:username,score:points});
 list.sort((a,b)=>b.score-a.score);
 list=list.slice(0,20);
 localStorage.setItem("myQuizRank",JSON.stringify(list));
 renderRank();
}

function renderRank(){
 let list=JSON.parse(localStorage.getItem("myQuizRank")||"[]");
 document.getElementById("ranking").innerHTML=list.length?
 list.map((p,n)=>`<div class="rank"><span>${["🥇","🥈","🥉"][n]|| (n+1)+ "."} ${safe(p.name)}</span><b>${p.score} 分</b></div>`).join(""):
 '<p class="small">目前還沒有玩家紀錄，快來挑戰吧！</p>';
}

function safe(s){
 return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

function again(){
 document.getElementById("result").classList.add("hidden");
 document.getElementById("home").classList.remove("hidden");
 document.getElementById("name").value="";
}
renderRank();
</script>
</body>
</html>
