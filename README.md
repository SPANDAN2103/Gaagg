<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BanglaSteps Functional</title>
<style>
body{font-family:Segoe UI,Arial;background:#222;color:#fff;margin:0;padding:10px;}
.card{background:#111;padding:15px;border-radius:12px;margin:10px;}
.day{padding:10px;background:#1f2a38;margin:8px;border-radius:8px;cursor:pointer;}
.day:hover{background:#2e4057;}
button{padding:10px;margin:5px;width:100%;border:none;border-radius:8px;}
.correct{background:green;}
.wrong{background:red;}
</style>
</head>
<body>

<div id="home">
<h1>BanglaSteps</h1>
<div class="card">
  <div class="day" onclick="startDay(1)">📘 Day 1 – Letters</div>
  <div class="day" onclick="startDay(2)">📗 Day 2 – Words</div>
  <div class="day" onclick="startDay(3)">📙 Day 3 – Sentences</div>
</div>
</div>

<div id="lesson" style="display:none;">
<h2 id="dayTitle"></h2>
<div id="content"></div>
<div id="quiz"></div>
<button onclick="next()">Next ➡️</button>
<button onclick="back()">⬅ Back</button>
</div>

<script>
// -------- DATA --------
// Full Bengali alphabet for Day 1
const letters=[
  {l:"অ",p:"Aw"},{l:"আ",p:"Aa"},{l:"ই",p:"Ee"},{l:"ঈ",p:"Eee"},
  {l:"উ",p:"U"},{l:"ঊ",p:"Uu"},{l:"ঋ",p:"Rri"},{l:"এ",p:"E"},
  {l:"ঐ",p:"Oi"},{l:"ও",p:"O"},{l:"ঔ",p:"Ou"},{l:"ক",p:"K"},
  {l:"খ",p:"Kh"},{l:"গ",p:"G"},{l:"ঘ",p:"Gh"},{l:"ঙ",p:"Ng"},
  {l:"চ",p:"Ch"},{l:"ছ",p:"Chh"},{l:"জ",p:"J"},{l:"ঝ",p:"Jh"},
  {l:"ঞ",p:"Ny"},{l:"ট",p:"T"},{l:"ঠ",p:"Th"},{l:"ড",p:"D"},
  {l:"ঢ",p:"Dh"},{l:"ণ",p:"N"},{l:"ত",p:"T"},{l:"থ",p:"Thh"},
  {l:"দ",p:"D"},{l:"ধ",p:"Dh"},{l:"ন",p:"N"},{l:"প",p:"P"},
  {l:"ফ",p:"Ph"},{l:"ব",p:"B"},{l:"ভ",p:"Bh"},{l:"ম",p:"M"},
  {l:"য",p:"J"},{l:"র",p:"R"},{l:"ল",p:"L"},{l:"শ",p:"Sh"},
  {l:"ষ",p:"Shh"},{l:"স",p:"S"},{l:"হ",p:"H"},{l:"ড়",p:"Rr"},
  {l:"ঢ়",p:"Rrh"},{l:"য়",p:"Y"}
];

// Day 2 sample words (expand to 50+)
const words=[
  {bn:"গাছ",p:"Gach",en:"Tree"},
  {bn:"জল",p:"Jol",en:"Water"},
  {bn:"সূর্য",p:"Surjo",en:"Sun"},
  {bn:"মাটি",p:"Mati",en:"Soil"},
  {bn:"পাখি",p:"Pakhi",en:"Bird"}
];

// Day 3 sample sentences (expand to 50+)
const sentences=[
  {bn:"আমি আম খাই",p:"Ami Aam Khai",en:"I eat mango"},
  {bn:"সে জল খায়",p:"Se Jol Khai",en:"She drinks water"},
  {bn:"তুমি স্কুলে যাও",p:"Tumi Skule Jao",en:"You go to school"}
];

let currentDay=0,index=0,canNext=false;

// -------- START DAY --------
function startDay(d){
  currentDay=d;
  index=0;
  document.getElementById("home").style.display="none";
  document.getElementById("lesson").style.display="block";
  document.getElementById("dayTitle").innerText="Day "+d+" Learning";
  load();
}

// -------- LOAD CONTENT --------
function load(){
  const content=document.getElementById("content");
  const quiz=document.getElementById("quiz");
  content.innerHTML=""; quiz.innerHTML="";
  canNext=false;

  if(currentDay===1){
    let l=letters[index];
    content.innerHTML=`<h2>${l.l} (${l.p})</h2>`;
    // Create 3 wrong + 1 correct options
    let options=[l.l];
    while(options.length<4){
      let r=letters[Math.floor(Math.random()*letters.length)].l;
      if(!options.includes(r)) options.push(r);
    }
    options.sort(()=>Math.random()-0.5);
    options.forEach(o=>{
      let b=document.createElement("button");
      b.innerText=o+" ("+l.p+")";
      b.onclick=()=>check(b,o,l.l);
      quiz.appendChild(b);
    });
  }
  else if(currentDay===2){
    let w=words[index];
    content.innerHTML=`<h2>${w.bn} (${w.p})</h2><p>English: ${w.en}</p>`;
    let options=[w.bn];
    while(options.length<4){
      let r=words[Math.floor(Math.random()*words.length)].bn;
      if(!options.includes(r)) options.push(r);
    }
    options.sort(()=>Math.random()-0.5);
    options.forEach(o=>{
      let b=document.createElement("button");
      b.innerText=o+" ("+w.p+")";
      b.onclick=()=>check(b,o,w.bn);
      quiz.appendChild(b);
    });
  }
  else if(currentDay===3){
    let s=sentences[index];
    content.innerHTML=`<h2>${s.bn} (${s.p})</h2><p>English: ${s.en}</p>`;
    quiz.innerHTML="";
  }
}

// -------- CHECK --------
function check(btn,val,ans){
  document.querySelectorAll("#quiz button").forEach(b=>b.onclick=null);
  if(val===ans){
    btn.classList.add("correct"); canNext=true; alert("✅ Correct!");
  } else {
    btn.classList.add("wrong"); canNext=false; alert("❌ Wrong!");
  }
}

// -------- NEXT --------
function next(){
  if(currentDay!==3 && !canNext){alert("✅ Answer correctly to continue"); return;}
  if(currentDay===1 && index<letters.length-1) index++;
  else if(currentDay===2 && index<words.length-1) index++;
  else if(currentDay===3 && index<sentences.length-1) index++;
  else{alert("🎉 Day "+currentDay+" Completed!"); index=0;}
  load();
}

// -------- BACK --------
function back(){
  document.getElementById("lesson").style.display="none";
  document.getElementById("home").style.display="block";
}
</script>

</body>
</html># Gaagg
