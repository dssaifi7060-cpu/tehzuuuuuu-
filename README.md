
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Tehzuuu 💗</title>

<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    background: #fff0f5;
    color: #663044;
    overflow-x: hidden;
    text-align: center;
}

html {
    scroll-behavior: smooth;
}

section {
    padding: 75px 20px;
}

h1, h2, .script {
    font-family: 'Dancing Script', cursive;
}

h1 {
    font-size: clamp(3rem, 11vw, 5rem);
    color: #e83e79;
}

h2 {
    font-size: 2.7rem;
    color: #df3974;
    margin-bottom: 20px;
}

p {
    line-height: 1.9;
    font-size: 15px;
}

button {
    border: none;
    padding: 14px 27px;
    border-radius: 30px;
    background: #ed4d87;
    color: white;
    font-size: 15px;
    cursor: pointer;
    margin: 10px;
    box-shadow: 0 5px 15px #ed4d8740;
    transition: .3s;
}

button:hover {
    transform: scale(1.07);
    background: #cf2866;
}

.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    background: linear-gradient(135deg, #ffe0eb, #fff5f8, #ffc9dc);
    position: relative;
    overflow: hidden;
}

.hero .subtitle {
    margin: 15px;
    font-size: 17px;
}

.hero .heart {
    font-size: 65px;
    animation: heartbeat 1.2s infinite;
}

@keyframes heartbeat {
    0%,100% {transform:scale(1)}
    50% {transform:scale(1.2)}
}

.floating {
    position: fixed;
    bottom: -30px;
    pointer-events: none;
    z-index: 10;
    animation: floatUp 7s linear forwards;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

.card {
    max-width: 650px;
    margin: auto;
    padding: 30px;
    border-radius: 25px;
    background: #ffffffd9;
    box-shadow: 0 10px 35px #d94d7720;
}

.memory-grid {
    max-width: 900px;
    margin: 30px auto;
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
    gap: 18px;
}

.memory {
    background: white;
    padding: 12px;
    border-radius: 18px;
    box-shadow: 0 6px 20px #d94d7720;
    transition: .3s;
}

.memory:hover {
    transform: translateY(-8px) rotate(-1deg);
}

.memory img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    border-radius: 13px;
}

.memory p {
    padding: 12px 5px 3px;
    font-family: 'Dancing Script', cursive;
    font-size: 23px;
}

.letter {
    max-width: 700px;
    margin: auto;
    padding: 35px 25px;
    background: white;
    border-radius: 25px;
    box-shadow: 0 10px 35px #d94d7720;
    text-align: left;
}

.letter p {
    margin: 15px 0;
}

.cake {
    font-size: 100px;
    animation: bounce 2s infinite;
}

@keyframes bounce {
    50% {transform:translateY(-12px)}
}

.hidden-message {
    display: none;
    margin: 20px auto;
    max-width: 600px;
    padding: 25px;
    border-radius: 20px;
    background: white;
    animation: appear 1s;
}

@keyframes appear {
    from {opacity:0;transform:translateY(25px)}
    to {opacity:1;transform:translateY(0)}
}

footer {
    background: #fbd0df;
    padding: 35px 15px;
}

footer h2 {
    font-size: 2.3rem;
}

@media(max-width:500px) {
    section {padding: 60px 15px}
    .letter {padding: 25px 20px}
}
</style>
</head>

<body>

<!-- HERO -->
<section class="hero">

    <div class="heart">💗</div>

    <p class="script" style="font-size:27px">
        A special day for a special person
    </p>

    <h1>Happy Birthday</h1>

    <h1>Tehzuuu 💗</h1>

    <p class="subtitle">
        Today is all about your happiness, your smile
        and all the beautiful moments you deserve. ✨
    </p>

    <button onclick="document.getElementById('memories').scrollIntoView()">
        Open Your Surprise 🎁
    </button>

    <p style="margin-top:30px">Made with love & countless wishes ♡</p>

</section>

<!-- BIRTHDAY WISHES -->
<section>
    <h2>It's Your Special Day! 🎀</h2>

    <div class="card">
        <p>
            Happy Birthday to the most special person!
            May your day be filled with beautiful smiles,
            endless laughter, sweet surprises and unforgettable
            memories.
        </p>

        <br>

        <p>
            You deserve all the happiness in this world.
            Keep shining, keep smiling and never stop being
            the wonderful person you are. 💕
        </p>

        <p style="font-size:30px;margin-top:20px">
            🎂 🦋 🌷 💗 ✨
        </p>
    </div>
</section>

<!-- PHOTO MEMORIES -->
<section id="memories" style="background:#ffe2ed">
    <h2>Our Beautiful Memories 📸</h2>

    <p>Some moments are too precious to forget.</p>

    <div class="memory-grid">

        <div class="memory">
            <img src="photo1.jpg" alt="Beautiful memory">
            <p>Your beautiful smile 💗</p>
        </div>

        <div class="memory">
            <img src="photo2.jpg" alt="Special memory">
            <p>A moment to remember 🦋</p>
        </div>

        <div class="memory">
            <img src="photo3.jpg" alt="Happy memory">
            <p>My favourite memories 🌷</p>
        </div>

        <div class="memory">
            <img src="photo4.jpg" alt="Precious memory">
            <p>Forever a beautiful moment ✨</p>
        </div>

    </div>

    <p style="margin-top:20px">
        Every picture tells a little story. 💕
    </p>
</section>

<!-- HEART TOUCHING LETTER -->
<section>
    <h2>A Little Letter For You 💌</h2>

    <div class="letter">

        <h2 style="font-size:35px">Dear Tehzuuu,</h2>

        <p>
            On your birthday, I just want to remind you how
            special you are. Words are never enough to express
            how much happiness your presence brings.
        </p>

        <p>
            I hope life gives you countless reasons to smile.
            May all your dreams come closer, may your worries
            become lighter and may every new chapter bring
            something beautiful.
        </p>

        <p>
            Thank you for being a beautiful part of my life.
            Every little conversation, every laugh and every
            special moment means more than words can explain.
        </p>

        <p>
            No matter how busy life becomes, I hope you never
            forget how precious and appreciated you are.
        </p>

        <p>
            Keep smiling, keep dreaming and always be yourself.
        </p>

        <h2 style="font-size:30px;text-align:right">
            With lots of love 💗
        </h2>

    </div>
</section>

<!-- CAKE SURPRISE -->
<section style="background:#ffe2ed">

    <h2>Make A Birthday Wish! 🎂</h2>

    <div class="cake">🎂</div>

    <p>
        Close your eyes, make a beautiful wish
        and tap the button below! ✨
    </p>

    <button onclick="cakeSurprise()">
        Make A Wish 💫
    </button>

    <div class="hidden-message" id="cakeMessage">
        <h2>Happy Birthday! 💗</h2>
        <p>
            May every beautiful wish in your heart
            find its way into reality.
            Keep shining, princess! 🌷
        </p>
        <div style="font-size:35px">🎉 🎀 🦋 🎁</div>
    </div>

</section>

<!-- FINAL SURPRISE -->
<section>

    <h2>One Last Surprise 💝</h2>

    <div class="card">

        <p>
            If I could gift you one thing today,
            it would be the ability to see yourself
            through the eyes of the people who appreciate you.
        </p>

        <br>

        <p>
            You would see just how wonderful,
            valuable and special you truly are. 💗
        </p>

        <button onclick="finalSurprise()">
            Click For A Secret Message 💌
        </button>

        <div class="hidden-message" id="secretMessage">
            <h2>You Are Special! 🥹💗</h2>

            <p>
                Here's to more laughter, more happiness,
                more adventures and countless beautiful
                memories ahead.
            </p>

            <h2>Love You! 💗</h2>

            <p>Happy Birthday, Tehzuuu! 🎂</p>
        </div>

    </div>

</section>

<!-- MUSIC -->
<section style="padding:35px 15px;background:#ffe2ed">

    <h2>Birthday Vibes 🎶</h2>

    <p>Play your favourite birthday song here!</p>

    <audio id="music" loop>
        <source src="music.mp3" type="audio/mpeg">
    </audio>

    <button onclick="toggleMusic()" id="musicBtn">
        ▶ Play Music 🎵
    </button>

</section>

<footer>
    <h2>Made Just For You 💗</h2>

    <p>
        A little website, a thousand feelings
        and endless birthday wishes.
    </p>

    <p style="margin-top:15px">
        Forever wishing happiness for you. 🦋
    </p>

    <p style="margin-top:20px;font-size:12px">
        © Birthday Special | With Love 💕
    </p>
</footer>

<script>

// Floating hearts
const emojis = ["💗","💕","💖","🌸","🦋","✨"];

function createHeart() {
    const heart = document.createElement("div");

    heart.className = "floating";
    heart.innerHTML =
        emojis[Math.floor(Math.random()*emojis.length)];

    heart.style.left = Math.random()*100 + "vw";
    heart.style.fontSize = (15+Math.random()*25) + "px";
    heart.style.animationDuration = (4+Math.random()*5) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 9000);
}

setInterval(createHeart, 450);

// Cake surprise
function cakeSurprise() {
    document.getElementById("cakeMessage").style.display = "block";

    for(let i=0;i<30;i++) {
        setTimeout(createHeart, i*80);
    }
}

// Secret message
function finalSurprise() {
    document.getElementById("secretMessage").style.display = "block";

    for(let i=0;i<35;i++) {
        setTimeout(createHeart, i*70);
    }
}

// Music player
function toggleMusic() {
    const music = document.getElementById("music");
    const btn = document.getElementById("musicBtn");

    if(music.paused) {
        music.play().then(() => {
            btn.innerHTML = "❚❚ Pause Music 🎵";
        }).catch(() => {
            alert("Please add your music.mp3 file first!");
        });
    } else {
        music.pause();
        btn.innerHTML = "▶ Play Music 🎵";
    }
}

</script>

</body>
</html>
# tehzuuuuuu-
birthdayyyyyy girllll 💗
