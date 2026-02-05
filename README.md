# san-valentin
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>San Valentín 💖</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Librería de confeti -->
<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

<style>
    body {
        margin: 0;
        height: 100vh;
        background: linear-gradient(180deg, #ff9acb, #ff5fa2);
        display: flex;
        justify-content: center;
        align-items: center;
        font-family: Arial, sans-serif;
        overflow: hidden;
    }

    .card {
        background: #ffb3d9;
        padding: 25px;
        border-radius: 20px;
        width: 90%;
        max-width: 350px;
        text-align: center;
        box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        z-index: 2;
    }

    h2, p {
        color: #4a0033;
    }

    .question {
        background: #ffcce6;
        padding: 15px;
        border-radius: 15px;
        margin: 15px 0;
        font-weight: bold;
        color: #4a0033;
    }

    .buttons {
        display: flex;
        justify-content: space-around;
        margin-top: 20px;
    }

    button {
        padding: 12px 22px;
        border: none;
        border-radius: 20px;
        font-size: 16px;
        cursor: pointer;
        transition: transform 0.3s;
    }

    .yes {
        background: #ff2f92;
        color: white;
    }

    .no {
        background: #e0e0e0;
        color: #333;
    }
</style>
</head>
<body>

<div class="card">
    <h2>Hey Beresita 💖</h2>
    <p>Samuel tiene una pregunta</p>

    <div class="question">
        ¿Quieres ser mi San Valentín chiquita hermosa 🥺?
    </div>

    <div class="buttons">
        <button id="yesBtn" class="yes" onclick="acepta()">Sí 💕</button>
        <button class="no" onclick="rechaza()">No</button>
    </div>
</div>

<script>
let scale = 1;

function acepta() {
    confetti({
        particleCount: 200,
        spread: 100,
        origin: { y: 0.6 }
    });
}

function rechaza() {
    scale += 0.3;
    document.getElementById("yesBtn").style.transform = `scale(${scale})`;
}
</script>

</body>
</html>
