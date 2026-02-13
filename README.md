<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>¿Quieres ser mi San Valentín?</title>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&family=Quicksand:wght@400;700&display=swap" rel="stylesheet">
<style>
    body {
        margin: 0;
        padding: 0;
        font-family: 'Quicksand', sans-serif;
        background: linear-gradient(135deg, #ffd6e7, #ffeef5);
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        overflow-x: hidden;
        position: relative;
    }

    .heart {
        position: fixed;
        bottom: -20px;
        font-size: 20px;
        animation: floatUp 8s linear infinite;
        opacity: 0.8;
        pointer-events: none;
    }

    @keyframes floatUp {
        0% { transform: translateY(0) scale(1); opacity: 0.8; }
        100% { transform: translateY(-110vh) scale(1.6); opacity: 0; }
    }

    .card {
        background: white;
        width: 92%;
        max-width: 820px;
        padding: 44px;
        border-radius: 28px;
        box-shadow: 0 25px 50px rgba(0,0,0,0.12);
        text-align: center;
        position: relative;
        z-index: 2;
    }

    h1 {
        font-family: 'Great Vibes', cursive;
        color: #ff3f86;
        font-size: 72px;
        margin: 0 0 18px 0;
        line-height: 1.1;
    }

    p {
        color: #444;
        font-size: 19px;
        line-height: 1.8;
    }

    .gallery {
        margin-top: 26px;
        display: flex;
        gap: 16px;
        justify-content: center;
        flex-wrap: wrap;
    }

    .gallery img {
        width: 230px;
        border-radius: 20px;
        box-shadow: 0 12px 28px rgba(0,0,0,0.18);
    }

    .buttons {
        margin-top: 34px;
        display: flex;
        justify-content: center;
        gap: 16px;
        flex-wrap: wrap;
        position: relative;
    }

    button {
        padding: 13px 28px;
        border: none;
        border-radius: 30px;
        font-size: 17px;
        cursor: pointer;
        transition: 0.25s ease;
        font-weight: 700;
    }

    .yes { background-color: #ff3f86; color: white; }
    .no { background-color: #999; color: white; position: relative; }

    .overlay, .popup { display: none; }

    .overlay {
        position: fixed; inset: 0;
        background: rgba(0,0,0,0.4);
        z-index: 5;
    }

    .popup {
        position: fixed;
        top: 50%; left: 50%;
        transform: translate(-50%, -50%);
        background: white;
        padding: 30px;
        border-radius: 20px;
        box-shadow: 0 20px 40px rgba(0,0,0,0.25);
        text-align: center;
        z-index: 10;
    }

    .final-msg {
        margin-top: 22px;
        font-size: 22px;
        color: #ff3f86;
        font-weight: 700;
        display: none;
    }
</style>
</head>
<body>

<audio id="bgMusic" autoplay loop>
    <source src="./harvey.m4a" type="audio/mp4">
</audio>

<div class="card">
    <h1>¿Quieres ser mi San Valentín?</h1>

    <p>
    Hola mi vida hermosa esta cartita es para el amor de mi vida, la persona que más amo sobre la tierra y quería pedirte que fueras mi san Valentín cosita preciosa, todos estos meses contigo han sido los mejores para mí aprecio todo de ti mi vida linda desde que llegaste a mi vida supe que eras la razón de mi existir y solo quiero seguir a tu ladito hasta que mi corazón que es tuyo debe de latir, te amo mi Katsita linda muuuaaak, ahora sí la pregunta amorcito bello ¿quisieras ser mi san Valentín este 14 de febrero mi vida?
    </p>

    <div class="gallery">
        <img src="./dibujo.png" alt="dibujo">
        <img src="./foto.jpg" alt="foto">
    </div>

    <div class="buttons" id="btnArea">
        <button class="yes" onclick="celebrate('Sabía que dirías que sí ❤️')">Siiiiiiiiii mi vida</button>
        <button class="yes" onclick="celebrate('Te amuuuu demasiado ❤️')">Obvio que si cosita preciosa te amuuuu</button>
        <button class="no" id="noBtn">No :(</button>
    </div>

    <div class="final-msg" id="finalMsg">💘 Sabía que eras la indicada 💘</div>
</div>

<div class="overlay" id="overlay"></div>

<div class="popup" id="popup">
    <h2>¿Estás segura?</h2>
    <div class="buttons">
        <button class="no" onclick="growNo()">Si :(</button>
        <button class="yes" id="yesConfirm" onclick="closePopup()">No</button>
    </div>
</div>

<script>
    let scale = 1;
    const noBtn = document.getElementById('noBtn');
    const overlay = document.getElementById('overlay');
    const popup = document.getElementById('popup');
    const bgMusic = document.getElementById('bgMusic');

    function moveButton() {
        const x = Math.random() * 220 - 110;
        const y = Math.random() * 140 - 70;
        noBtn.style.transform = `translate(${x}px, ${y}px)`;
    }

    noBtn.addEventListener('touchstart', moveButton);
    noBtn.addEventListener('mouseover', moveButton);
    noBtn.addEventListener('click', showPopup);

    function showPopup() {
        overlay.style.display = 'block';
        popup.style.display = 'block';
    }

    function closePopup() {
        overlay.style.display = 'none';
        popup.style.display = 'none';
    }

    function growNo() {
        scale += 0.3;
        document.getElementById('yesConfirm').style.transform = `scale(${scale})`;
    }

    function createHeart(big=false) {
        const heart = document.createElement('div');
        heart.classList.add('heart');
        heart.innerText = '💗';
        heart.style.left = Math.random() * 100 + 'vw';
        heart.style.fontSize = (big ? Math.random()*30+30 : Math.random()*20+15) + 'px';
        heart.style.animationDuration = (Math.random() * 5 + 5) + 's';
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 9000);
    }

    setInterval(() => createHeart(false), 350);

    function celebrate(msg){
        alert(msg);
        for(let i=0;i<25;i++) setTimeout(()=>createHeart(true), i*60);
        document.getElementById('finalMsg').style.display='block';
    }

    document.body.addEventListener('click', function() {
        bgMusic.play().catch(()=>{});
    }, { once: true });
</script>

</body>
</html>
