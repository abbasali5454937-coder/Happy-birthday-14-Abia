<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy 14th Birthday Abia 🎂</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}

/* 🌈 Animated Luxury Background */
body{
  min-height:100vh;
  background:linear-gradient(-45deg,#ff5fa2,#6a5cff,#3ad6c5,#ffd166);
  background-size:500% 500%;
  animation:bgMove 14s ease infinite;
  color:white;
  text-align:center;
  overflow-x:hidden;
}

@keyframes bgMove{
  0%{background-position:0% 50%}
  50%{background-position:100% 50%}
  100%{background-position:0% 50%}
}

section{padding:45px 20px;animation:fadeUp 1.8s}
@keyframes fadeUp{
  from{opacity:0;transform:translateY(50px)}
  to{opacity:1;transform:translateY(0)}
}

h1{
  font-size:3rem;
  text-shadow:0 0 20px rgba(255,255,255,.8);
}
h2{margin:15px 0}

/* ✨ Glass Cards */
.card{
  background:rgba(255,255,255,.2);
  backdrop-filter:blur(18px);
  border-radius:35px;
  padding:35px;
  max-width:950px;
  margin:30px auto;
  box-shadow:0 30px 60px rgba(0,0,0,.35);
}

.long{text-align:left;line-height:2;font-size:1.05rem}

button{
  padding:15px 30px;
  border:none;
  border-radius:40px;
  background:linear-gradient(135deg,#fff,#ffe4f1);
  color:#ff2f7a;
  font-size:1rem;
  cursor:pointer;
  margin:10px;
  transition:.35s;
}
button:hover{
  transform:scale(1.12);
  box-shadow:0 0 25px rgba(255,255,255,.9);
}

input{
  padding:12px;
  border-radius:20px;
  border:none;
  margin-top:10px;
  width:220px;
  text-align:center;
}

/* 🎉 Floating Effects */
.fx{
  position:fixed;
  top:-20px;
  font-size:18px;
  animation:fall linear infinite;
}
@keyframes fall{
  to{transform:translateY(120vh) rotate(360deg);opacity:0}
}

/* 🌙 Dark Mode */
.dark{
  background:linear-gradient(-45deg,#0f0c29,#302b63,#24243e);
}

.footer{padding:30px;opacity:.85}
</style>
</head>

<body>

<section>
  <h1>🎉 Happy 14th Birthday Abia 🎉</h1>
  <h2 id="typing"></h2>
  <button onclick="toggleDark()">🌙 Toggle Mood</button>
</section>

<section>
  <div class="card">
    <h2>💖 A Message From the Heart</h2>
    <p class="long">
      Dear Abia,<br><br>
      Today you turn 14, and this moment is a celebration of the beautiful person you are becoming. Fourteen is the age where confidence begins to grow, dreams start to feel real, and your voice becomes stronger than ever before.  
      <br><br>
      You have a heart full of kindness, a smile that makes people feel safe, and a soul that shines quietly but powerfully. Never let anyone make you doubt your worth — you are enough exactly as you are.  
      <br><br>
      May this year bring you joy that feels peaceful, friendships that feel real, and dreams that excite you. Believe in yourself even on the days when things feel hard.  
      <br><br>
      Happy 14th Birthday, Abia. The world is brighter because of you 💕
    </p>
  </div>
</section>

<section>
  <div class="card">
    <h2>⏳ Countdown to Your Day</h2>
    <p id="countdown"></p>
  </div>
</section>

<section>
  <div class="card">
    <h2>🎮 Click Challenge</h2>
    <p id="score">0</p>
    <button onclick="clickGame()">Click ✨</button>
  </div>
</section>

<section>
  <div class="card">
    <h2>🎁 Surprise Box</h2>
    <button onclick="surprise()">Open 💝</button>
    <p id="surpriseText"></p>
  </div>
</section>

<section>
  <div class="card">
    <h2>🌸 Wish Generator</h2>
    <button onclick="wish()">Generate ✨</button>
    <p id="wish"></p>
  </div>
</section>

<section>
  <div class="card">
    <h2>🧠 Mini Quiz</h2>
    <p>What makes Abia special?</p>
    <button onclick="quiz()">Her Kind Heart 💖</button>
    <button onclick="quiz()">Her Smile 🌸</button>
    <button onclick="quiz()">Everything ✨</button>
    <p id="quizResult"></p>
  </div>
</section>

<section>
  <div class="card">
    <h2>🔒 Secret Message</h2>
    <p>Password hint: her name 😉</p>
    <input id="pass" placeholder="Enter password">
    <br>
    <button onclick="unlock()">Unlock 🔑</button>
    <p id="secret"></p>
  </div>
</section>

<section>
  <div class="card">
    <h2>💫 Memory Button</h2>
    <button onclick="memory()">Tap 💭</button>
    <p id="memoryText"></p>
  </div>
</section>

<div class="footer">
  Made with 💖 only for Abia — 14 unforgettable years ✨
</div>

<script>
/* ✍ Typing */
const text="Welcome to your magical birthday world ✨";
let i=0;
setInterval(()=>{
  if(i<text.length){
    document.getElementById("typing").innerHTML+=text[i++];
  }
},90);

/* ⏳ Countdown */
function update(){
  let bday=new Date(new Date().getFullYear(),11,19);
  let now=new Date();
  let d=bday-now;
  document.getElementById("countdown").innerText=
  Math.max(0,Math.floor(d/86400000))+" days left 🎂";
}
setInterval(update,1000);update();

/* 🎮 Game */
let s=0;
function clickGame(){
  s++;
  document.getElementById("score").innerText=s;
}

/* 🎁 Surprise */
function surprise(){
  document.getElementById("surpriseText").innerText=
  "You are stronger and more loved than you realize 💖";
}

/* 🌸 Wishes */
const wishes=[
  "May happiness follow you 🌈",
  "May your dreams grow bigger ✨",
  "May your smile never fade 💕",
  "May confidence be your power 💫",
  "Stay magical always 🌸"
];
function wish(){
  document.getElementById("wish").innerText=
  wishes[Math.floor(Math.random()*wishes.length)];
}

/* 🧠 Quiz */
function quiz(){
  document.getElementById("quizResult").innerText="Correct 😄✨";
}

/* 🔒 Secret */
function unlock(){
  if(pass.value.toLowerCase()=="abia"){
    secret.innerText="You are deeply loved. Never forget that 💖";
  }else{
    secret.innerText="Wrong password 😜";
  }
}

/* 💫 Memory */
function memory(){
  memoryText.innerText="This moment was made only for you 💕";
}

/* 🌙 Dark Mode */
function toggleDark(){
  document.body.classList.toggle("dark");
}

/* 🎉 Effects */
setInterval(()=>{
  let e=document.createElement("div");
  e.className="fx";
  e.innerHTML=["🎉","✨","💖","🌸","🎂","💫"][Math.floor(Math.random()*6)];
  e.style.left=Math.random()*100+"vw";
  e.style.animationDuration=(3+Math.random()*4)+"s";
  document.body.appendChild(e);
  setTimeout(()=>e.remove(),7000);
},250);
</script>

</body>
</html>
