<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Senin İçin 💚</title>
<style>
body {
    margin: 0;
    height: 100vh;
    background: radial-gradient(circle at top, #ffafbd, #ffc3a0);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    font-family: 'Poppins', sans-serif;
}

h1 {
    color: white;
    font-size: 6vw; /* Responsive başlık */
    margin-bottom: 5vh;
    text-shadow: 0 0 15px #fff;
    animation: glow 2s ease-in-out infinite alternate;
    text-align: center;
}

@keyframes glow {
    from { text-shadow: 0 0 5px #fff, 0 0 10px #ff77a9, 0 0 20px #ff77a9; }
    to { text-shadow: 0 0 10px #fff, 0 0 20px #ff4b8a, 0 0 40px #ff4b8a; }
}

.button-container {
    display: flex;
    gap: 5vw;
    z-index: 10;
}

button {
    background-color: #28a745;
    color: white;
    border: none;
    padding: 3vh 6vw; /* Responsive padding */
    font-size: 4vw; /* Responsive font */
    border-radius: 12px;
    cursor: pointer;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    transition: transform 0.2s ease, box-shadow 0.3s ease;
}

button:hover {
    transform: scale(1.1);
    box-shadow: 0 6px 15px rgba(0,0,0,0.3);
}

.heart {
    position: absolute;
    color: #fff;
    font-size: 6vw;
    animation: fall 5s linear infinite;
    opacity: 0.8;
}

@keyframes fall {
    0% { transform: translateY(-10vh) scale(0.8); opacity: 1; }
    100% { transform: translateY(110vh) scale(1.2); opacity: 0; }
}
</style>
</head>
<body>

<h1>Beni seviyor musun? 💚</h1>

<div class="button-container">
    <button onclick="nextStep()">Evet</button>
    <button onclick="nextStep()">Evet</button>
</div>

<audio id="bgMusic" loop>
    <source src="muzik.mp3" type="audio/mpeg">
    Tarayıcınız ses oynatamıyor.
</audio>

<script>
const createHeart = () => {
    const heart = document.createElement('div');
    heart.classList.add('heart');
    heart.innerText = '💚';
    heart.style.left = Math.random() * 100 + 'vw';
    heart.style.animationDuration = (3 + Math.random() * 3) + 's';
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 6000);
};
setInterval(createHeart, 300);

function nextStep() {
    document.body.innerHTML = `
        <h1 style="color:white; text-align:center; font-size:6vw; animation: glow 2s ease-in-out infinite alternate;">
            Ben de seni çok seviyorum her şeyim 💖
        </h1>
    `;
    const audio = document.getElementById('bgMusic');
    audio.play().catch(err => console.log('Müzik çalmadı:', err));
    setInterval(createHeart, 300);
}
</script>

</body>
</html
