
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Aakansha ❤️</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ff758c, #ff7eb3, #ffb6c1);
    color: white;
    overflow-x: hidden;
    text-align: center;
}

.container {
    width: 90%;
    max-width: 450px;
    padding: 30px 20px;
    background: rgba(255,255,255,0.15);
    border: 1px solid rgba(255,255,255,0.4);
    border-radius: 25px;
    box-shadow: 0 10px 35px rgba(0,0,0,0.15);
    z-index: 2;
}

.heart {
    font-size: 75px;
    animation: beat 1s infinite;
}

h1 {
    font-size: 38px;
    margin: 15px 0;
}

p {
    font-size: 18px;
    line-height: 1.7;
}

button {
    padding: 15px 28px;
    background: white;
    color: #ff4081;
    border: none;
    border-radius: 30px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 15px;
}

#surprise {
    display: none;
    margin-top: 25px;
    animation: appear 1s;
}

#surprise h2 {
    font-size: 30px;
}

@keyframes beat {
    50% { transform: scale(1.2); }
}

@keyframes appear {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.floating {
    position: fixed;
    bottom: -40px;
    animation: floatUp 7s linear forwards;
    pointer-events: none;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="container">

    <div class="heart">❤️</div>

    <h1>Hey Aakansha! 🥰</h1>

    <p>
        Pata hai Aakansha... ❤️<br>
        Tumhari smile mere liye bahut special hai.<br>
        Tum naraz hoti ho toh achha nahi lagta.
    </p>

    <p>
        Agar mujhse koi galti hui hai,<br>
        toh dil se SORRY! 🥺
    </p>

    <h2>Please maan jao na! 💗</h2>

    <button onclick="showSurprise()">
        Click Karo Aakansha ❤️
    </button>

    <div id="surprise">
        <h2>I LOVE YOU AAKANSHA ❤️</h2>
        <p>
            Tum mere liye bahut special ho! 🥹<br>
            Ek pyari si smile de do na! 😘
        </p>
        <h2>Forever & Always 💕</h2>
        <p>Lots of Love ❤️</p>
    </div>

</div>

<script>
function showSurprise() {
    document.getElementById("surprise").style.display = "block";

    for(let i = 0; i < 30; i++) {
        setTimeout(createHeart, i * 100);
    }
}

function createHeart() {
    const heart = document.createElement("div");
    heart.className = "floating";
    heart.innerHTML = ["❤️","💖","💕","🌹","😘"][
        Math.floor(Math.random() * 5)
    ];

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (20 + Math.random() * 25) + "px";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 7000);
}

setInterval(createHeart, 800);
</script>

</body>
</html>
