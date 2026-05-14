<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Math Quiz PRO</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{
    font-family: Arial, sans-serif;
    text-align:center;
    margin:0;
    background: linear-gradient(135deg,#667eea,#764ba2);
    color:white;
    transition: background 0.5s;
    overflow-x:hidden;
}
header{
    font-size:28px;
    margin:50px 0;
    font-weight:bold;
    animation:zoomIn 1.5s ease forwards;
}
.container{margin-top:20px;}
button{
    padding:10px 20px;
    margin:6px;
    border:none;
    border-radius:8px;
    cursor:pointer;
}
.answers button{display:block;margin:10px auto;}
.info{margin-top:15px;font-size:18px;}
table{margin:0 auto;border-collapse:collapse;width:70%;}
td,th{border:1px solid white;padding:8px 15px;}
.hidden{display:none;}
@keyframes zoomIn{
0%{transform:scale(0);opacity:0;}
100%{transform:scale(1);opacity:1;}
}
.socials{
    position:fixed;
    left:10px;
    bottom:10px;
    background:rgba(0,0,0,0.3);
    padding:10px;
    border-radius:8px;
    text-align:left;
}
.socials a{color:white;display:block;margin:3px;}
.secret-btn{
    position:fixed;
    right:10px;
    bottom:10px;
    background:transparent;
    color:transparent;
    width:50px;
    height:50px;
    cursor:pointer;
    border:none;
}
.coin{
    position:absolute;
    width:30px;
    height:30px;
    border-radius:50%;
    background:yellow;
    animation:fly 1s ease forwards;
}
@keyframes fly{
    0%{transform:translate(0,0);opacity:1;}
    100%{transform:translate(0,-200px);opacity:0;}
}
</style>
</head>
<body>

<header id="intro">Created by Azizbek Matkerimov</header>

<div class="container">

<div id="menu">
<h3>High Score: <span id="highScore">9999999</span></h3>
<h3>Coins: <span id="coins">9999999</span></h3>
<button onclick="startGame('easy')">Easy</button>
<button onclick="startGame('medium')">Medium</button>
<button onclick="startGame('hard')">Hard</button>
<br>
<button onclick="openShop()">Shop</button>
<button onclick="openLeaderboard()">Leaderboard</button>
</div>

<div id="game" class="hidden">
<h2 id="question"></h2>
<div class="answers">
<button onclick="checkAnswer(0)" id="btn0"></button>
<button onclick="checkAnswer(1)" id="btn1"></button>
<button onclick="checkAnswer(2)" id="btn2"></button>
</div>
<div class="info">
Score: <span id="score">0</span> |
Time: <span id="time">20</span>s
</div>
<button onclick="goToMenu()">Back to Menu</button>
</div>

<div id="gameover" class="hidden">
<h2>Time's Up!</h2>
<h3>You solved <span id="finalSolved"></span> questions</h3>
<button onclick="endGameMenu()">Back to Menu</button>
</div>

<div id="shop" class="hidden">
<h2>Shop</h2>
<h3>Coins: <span id="shopCoins">9999999</span></h3>
<button onclick="buyCoins(10,'btnCoins')" id="btnCoins">Buy 10 Coins (0 coins)</button>
<button onclick="buyBackground('red',50,'btnRed')" id="btnRed">Red Background (50 coins)</button>
<button onclick="buyBackground('blue',50,'btnBlue')" id="btnBlue">Blue Background (50 coins)</button>
<button onclick="openTelegram()">Contact Developer</button>
<br>
<button onclick="goToMenu()">Back to Menu</button>
</div>

<div id="leaderboard" class="hidden">
<h2>Leaderboard</h2>
<table id="leaderboardTable"></table>
<button onclick="goToMenu()">Back to Menu</button>
</div>

<div class="socials" id="socials">
We in socials!!
<a href="https://www.youtube.com/@70-75_legend" target="_blank">YouTube</a>
<a href="https://www.instagram.com/_a.y.b.a.t.o.v_j.r_/" target="_blank">Instagram</a>
<a href="https://t.me/etomoybro" target="_blank">Telegram</a>
</div>

<button class="secret-btn" onclick="playVsDev()"></button>

</div>

<script>
let score=0, questionsSolved=0, timeLeft=20, timer, difficulty="easy";
let correctAnswer, answers=[];
let coins = 9999999;
let productTimers = {};

let leaderboard = [{rank:"Admin", name:"Azizbek Matkerimov", score:9999999}];

function hideAll(){
    document.getElementById("menu").classList.add("hidden");
    document.getElementById("game").classList.add("hidden");
    document.getElementById("gameover").classList.add("hidden");
    document.getElementById("shop").classList.add("hidden");
    document.getElementById("leaderboard").classList.add("hidden");
}

function showMenu(){
    hideAll();
    document.getElementById("menu").classList.remove("hidden");
    document.getElementById("socials").style.display='block'; 
}

function startGame(level){
    difficulty = level;
    score = 0;
    questionsSolved = 0;
    timeLeft = 20;
    document.getElementById("score").innerText=0;
    document.getElementById("time").innerText=20;
    hideAll();
    document.getElementById("game").classList.remove("hidden");
    document.getElementById("socials").style.display='none'; 
    generateQuestion();
    startTimer();
}

function generateQuestion(){
    let ops=['+','-','*'];
    let op=ops[Math.floor(Math.random()*3)];
    let max=difficulty==="easy"?10:difficulty==="medium"?25:50;
    let n1=Math.floor(Math.random()*max)+1;
    let n2=Math.floor(Math.random()*max)+1;
    correctAnswer = op==='+'? n1+n2 : op==='-'? n1-n2 : n1*n2;
    document.getElementById("question").innerText = `${n1} ${op} ${n2}`;
    generateAnswers();
}

function generateAnswers(){
    answers=[correctAnswer];
    while(answers.length<3){
        let wrong = correctAnswer + Math.floor(Math.random()*10)-5;
        if(!answers.includes(wrong)) answers.push(wrong);
    }
    answers.sort(()=>Math.random()-0.5);
    btn0.innerText="A) "+answers[0];
    btn1.innerText="B) "+answers[1];
    btn2.innerText="C) "+answers[2];
    btn0.disabled=false;
    btn1.disabled=false;
    btn2.disabled=false;
}

function checkAnswer(i){
    questionsSolved++;
    if(answers[i]===correctAnswer) {
        score++;
    } else if(difficulty === "hard") {
        timeLeft -= 2;
        if(timeLeft < 0) timeLeft = 0;
        document.getElementById("time").innerText = timeLeft;
    }
    document.getElementById("score").innerText=score;
    generateQuestion();
}

function startTimer(){
    clearInterval(timer);
    timer=setInterval(()=>{
        if(document.getElementById("game").classList.contains("hidden")) return;
        timeLeft--;
        document.getElementById("time").innerText=timeLeft;
        if(timeLeft<=0){ clearInterval(timer); endGame(); }
    },1000);
}

function endGame(){
    document.getElementById("finalSolved").innerText = questionsSolved;
    hideAll();
    document.getElementById("gameover").classList.remove("hidden");
    document.getElementById("socials").style.display='block'; 
}

function endGameMenu(){ showMenu(); }

function goToLeaderboard(){
    hideAll();
    document.getElementById("leaderboard").classList.remove("hidden");
    let table = `<tr><th>Rank</th><th>Name</th><th>Score</th></tr>`;
    leaderboard.forEach(p=>{
        table+=`<tr><td>${p.rank}</td><td>${p.name}</td><td>${p.score}</td></tr>`;
    });
    document.getElementById("leaderboardTable").innerHTML = table;
}

function openLeaderboard(){ goToLeaderboard(); }
function openShop(){ hideAll(); document.getElementById("shop").classList.remove("hidden"); }
function goToMenu(){ showMenu(); }
function openTelegram(){ window.open("https://t.me/Jrjrjrjraybat","_blank"); }

function changeBackground(type){
    document.body.style.background=type==='red'?'red': type==='blue'?'blue':'#667eea';
}

function buyCoins(amount, btnId){
    coins+=amount;
    document.getElementById("coins").innerText = coins;
    document.getElementById("shopCoins").innerText = coins;
    disableProduct(btnId);
}

function buyBackground(type, price, btnId){
    if(coins>=price){
        coins-=price;
        document.getElementById("coins").innerText = coins;
        document.getElementById("shopCoins").innerText = coins;
        changeBackground(type);
        disableProduct(btnId);
    } else alert("Not enough coins!");
}

function disableProduct(btnId){
    let btn=document.getElementById(btnId);
    btn.disabled=true;
    setTimeout(()=>{btn.disabled=false;},120000); 
}

function playVsDev(){ 
    window.open("https://youtube.com/shorts/fI8MkHd0RXI?si=mHWYHCTHs17ntudc","_blank"); 
}

window.onload = ()=>{ 
    setTimeout(()=>{ showMenu(); },1500);
};
</script>

</body>
</html>[preview.html](https://github.com/user-attachments/files/27767208/preview.html)
# math-pro-max
So, everyone, CAN YOU make my game popular? ||
