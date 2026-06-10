<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Amulyaa 🎉</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ffafbd, #ffc3a0);
    overflow-x: hidden;
    color: white;
    text-align: center;
}

/* Title */
h1 {
    font-size: 55px;
    margin-top: 30px;
    animation: glow 2s infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 10px #fff; }
    to { text-shadow: 0 0 25px #ff4b5c; }
}

/* Letter */
.letter {
    background: rgba(255,255,255,0.2);
    width: 80%;
    margin: auto;
    padding: 20px;
    border-radius: 15px;
    font-size: 18px;
    line-height: 1.6;
}

/* Button */
button {
    padding: 12px 25px;
    border: none;
    border-radius: 25px;
    font-size: 18px;
    cursor: pointer;
    margin-top: 20px;
}

/* Slideshow */
.slideshow {
    width: 300px;
    height: 300px;
    margin: 20px auto;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 0 15px rgba(0,0,0,0.3);
}

.slideshow img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Hearts */
.heart {
    position: absolute;
    color: red;
    font-size: 20px;
    animation: fall 6s linear infinite;
}

@keyframes fall {
    0% { transform: translateY(-10vh); }
    100% { transform: translateY(110vh); }
}

/* Fireworks canvas */
canvas {
    position: fixed;
    top: 0;
    left: 0;
    pointer-events: none;
}
</style>
</head>

<body>

<h1>🎉 Happy Birthday Amulyaa 🎉</h1>

<!-- MUSIC -->
<audio id="music" loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_c8c8a8b1a3.mp3?filename=happy-birthday-155461.mp3">
</audio>

<button onclick="startEverything()">🎶 Click to Start Surprise</button>

<!-- SLIDESHOW (replace images if you want) -->
<div class="slideshow">
    <img id="slide" src="https://source.unsplash.com/300x300/?birthday,girl,happy">
</div>

<!-- LETTER -->
<div class="letter">
<h2>💌 A Special Letter for Amulyaa</h2>
<p>
Dear Amulyaa,<br><br>

You are truly a wonderful person 💖  
Your smile brings happiness everywhere ✨<br><br>

On your birthday, I just want to wish you endless joy, success, and love 🎂  
May all your dreams come true one by one 🌟<br><br>

Stay the amazing person you are always 💕<br><br>

With love,<br>
<b>Your Special Friend 💌</b>
</p>
</div>

<h2 id="msg"></h2>

<canvas id="fireworks"></canvas>

<script>

/* MUSIC + START */
function startEverything() {
    document.getElementById("music").play();
    document.getElementById("msg").innerHTML = "🎉 Surprise Started for Amulyaa 🎉";

    createHearts();
    startFireworks();
    startSlideshow();
}

/* SLIDESHOW */
let images = [
    "https://source.unsplash.com/300x300/?birthday,party",
    "https://source.unsplash.com/300x300/?cake,happy",
    "https://source.unsplash.com/300x300/?flowers,gift",
    "https://source.unsplash.com/300x300/?celebration"
];

let i = 0;
function startSlideshow() {
    setInterval(() => {
        i = (i + 1) % images.length;
        document.getElementById("slide").src = images[i];
    }, 2000);
}

/* FALLING HEARTS */
function createHearts() {
    setInterval(() => {
        let h = document.createElement("div");
        h.className = "heart";
        h.innerHTML = "❤";
        h.style.left = Math.random() * 100 + "vw";
        h.style.fontSize = (15 + Math.random() * 20) + "px";
        document.body.appendChild(h);

        setTimeout(() => { h.remove(); }, 6000);
    }, 300);
}

/* FIREWORKS */
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let particles = [];

function startFireworks() {
    setInterval(createFirework, 800);
    animate();
}

function createFirework() {
    for (let i = 0; i < 30; i++) {
        particles.push({
            x: canvas.width/2,
            y: canvas.height/2,
            dx: (Math.random()-0.5)*6,
            dy: (Math.random()-0.5)*6,
            life: 100
        });
    }
}

function animate() {
    ctx.clearRect(0,0,canvas.width,canvas.height);

    particles.forEach((p, index) => {
        p.x += p.dx;
        p.y += p.dy;
        p.life--;

        ctx.fillStyle = "yellow";
        ctx.fillRect(p.x, p.y, 3, 3);

        if(p.life <= 0) particles.splice(index,1);
    });

    requestAnimationFrame(animate);
}
</script>

</body>
</html>
