Welcome to the Teste.html # <!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Divulgação Instagram</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Segue o Instagram!</h1>
        <p>Confira conteúdos incríveis do perfil:</p>
        <a class="instagram-btn" href="https://www.instagram.com/italo_244308/" target="_blank">@italo_244308</a>
    </div>

    <!-- Canvas para confetes -->
    <canvas id="confetti"></canvas>

    <script src="script.js"></script>
</body>
</html>## /* Estilo do corpo da página */
body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #f093fb, #f5576c);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    overflow: hidden;
    color: #fff;
    position: relative;
}

.container {
    text-align: center;
    background: rgba(0,0,0,0.3);
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 0 20px rgba(0,0,0,0.5);
    animation: fadeIn 1.5s ease-in-out;
}

h1 {
    font-size: 2.5rem;
    margin-bottom: 20px;
    text-shadow: 2px 2px 5px #000;
}

p {
    font-size: 1.2rem;
    margin-bottom: 30px;
}

/* Botão estilizado */
.instagram-btn {
    text-decoration: none;
    color: #fff;
    background: #e1306c;
    padding: 15px 30px;
    border-radius: 50px;
    font-weight: bold;
    transition: all 0.3s ease;
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

.instagram-btn:hover {
    background: #c1275b;
    transform: scale(1.1);
}

/* Animação */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(-20px);}
    to { opacity: 1; transform: translateY(0);}
}

/* Canvas confetes */
#confetti {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
}### const canvas = document.getElementById('confetti');
const ctx = canvas.getContext('2d');

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

const confettiCount = 100;
const confetti = [];

for(let i = 0; i < confettiCount; i++){
    confetti.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 6 + 4,
        d: Math.random() * confettiCount,
        color: `hsl(${Math.random()*360}, 100%, 50%)`,
        tilt: Math.random() * 10 - 10,
        tiltAngleIncrement: Math.random() * 0.07 + 0.05
    });
}

function draw(){
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    confetti.forEach(c => {
        ctx.beginPath();
        ctx.lineWidth = c.r / 2;
        ctx.strokeStyle = c.color;
        ctx.moveTo(c.x + c.tilt + c.r/4, c.y);
        ctx.lineTo(c.x + c.tilt, c.y + c.tilt + c.r/4);
        ctx.stroke();
    });
    update();
}

function update(){
    confetti.forEach(c => {
        c.tiltAngle += c.tiltAngleIncrement;
        c.y += (Math.cos(c.d) + 3 + c.r/2)/2;
        c.tilt = Math.sin(c.tiltAngle) * 15;

        if(c.y > canvas.height){
            c.x = Math.random() * canvas.width;
            c.y = -20;
            c.tilt = Math.random() * 10 - 10;
        }
    });
}

setInterval(draw, 20);

window.addEventListener('resize', () => {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;